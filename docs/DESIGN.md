# NOID Options: design

Physically settled, American-style **call and put options on NOID**, quoted and
settled in USDT. NOID collateral lives in Pruv contracts on Parano1d. USDT
collateral lives in an escrow contract on an EVM chain. A relayer committee
connects the two.

Futures do not exist for NOID. Options let a buyer insure a position without
liquidations or a price oracle. A put buyer is protected against a fall, and a
call buyer keeps the upside without holding the NOID.

## 1. Why this shape

Parano1d contracts (ABI 3, written in Pruv) have the following properties:

* Each contract has 16 instructions and two u64 registers. The only operations
  are `+ − min max` and comparisons.
* There are no loops, no cross-contract calls, no oracle and no timers.
  Time is measured in block height only, at about 30 s per block.
* A contract holds **only NOID**. Tokens and NFTs need the owner's secret to
  move, so a contract cannot custody them.
* A call consumes exactly one input, the contract itself. Its value only goes
  down, and it cannot see other payments.

So a contract on Parano1d cannot hold USDT, and cannot check that a USDT
payment happened. The design keeps each asset on the chain where it can be
locked:

| Leg | Chain | Locked by |
|---|---|---|
| NOID under a call | Parano1d | `CoveredCallVault` (Pruv) |
| NOID delivered on a put exercise | Parano1d | `PutDelivery` (Pruv) |
| USDT under a put, strike paid on a call exercise, bid premiums | EVM | `NoidOptions` (Solidity) |
| Cross-chain facts | Both | relayer committee, threshold attestations |

Settlement is physical: NOID is exchanged for USDT at the strike. No price is
needed to settle. The NOID/USDT price from SafeTrade (fallback CoinGecko) is
used only to suggest premiums.

## 2. Architecture

```
            Parano1d (PoW + recursive proofs)                       EVM testnet (USDT)
 ┌─────────────────────────────────────────────┐        ┌──────────────────────────────────┐
 │ CoveredCallVault  (writer's NOID)           │        │ NoidOptions                      │
 │   claim  : executor → pay ≥ lot to anyone,  │        │   options, ERC-1155 positions    │
 │            or close to writer               │        │   put collateral, strike escrow  │
 │   recover: writer after settle_height       │        │   bids (RFQ), committee M-of-N   │
 │ PutDelivery       (holder's NOID)           │        │                                  │
 │   claim  : executor closes → writer only,   │        │                                  │
 │            after EVM settlement             │        │                                  │
 │   recover: holder after deliver_by          │        │                                  │
 └───────────────▲─────────────────────────────┘        └───────────────▲──────────────────┘
                 │ paranoid_* RPC (local node)                          │ JSON-RPC
         ┌───────┴──────────────────────────────────────────────────────┴───────┐
         │ Relayer committee (N members, threshold M)                            │
         │   every member: verify vaults / deliveries on its own node, attest    │
         │   executor   : also holds the vault claim key, moves NOID out of     │
         │                call vaults and closes settled put deliveries;        │
         │                publishes portable receipts of each call              │
         └───────────────────────────────────────────────────────────────────────┘
```

## 3. Parano1d contracts (`contracts/no1d`)

Both contracts compile with the official `pruv` compiler. They pass
`pruv verify` (Z3), and the native-execution tests in `contracts/no1d/sim`
run them through Parano1d's own `ObjectOpening::check_call`.

### 3.1 CoveredCallVault: 5 of 16 instructions

| Field | Value |
|---|---|
| state | `[delivered = 0, tag = option_id]` (the tag gives each option its own address) |
| claim branch (`height < settle_height`) | authority **executor**; continue with a payout to any address; close → **writer** |
| recovery branch | authority **writer**; close → writer |
| limits | `max_payout = size`, `min_retained = 1`, `max_fee = vaultFee` |

The program runs on continuing calls:

```
require payout >= lot;                 // no fee-only calls, so fees cannot be drained
delivered += payout;
require delivered <= size;             // never more than the option covers
require retained + delivered >= size;  // fees come from the reserve, never from NOID owed to holders
```

Verified postconditions: `delivered` never decreases, `tag` never changes, and
`delivered <= max(size, old(delivered))`.

The writer funds `size + (size/lot + 1) × vaultFee`. The reserve covers the
largest possible number of deliveries plus the final close.

### 3.2 PutDelivery: 0 instructions (policy only)

| Field | Value |
|---|---|
| state | `[amount, exercise_id]`, constant tags that bind the address to one exercise |
| claim branch (`height < deliver_by`) | authority **executor**; close only, to **writer** |
| recovery branch | authority **holder**; close only, to holder |

The holder funds `amount + vaultFee`, so after the closing fee the writer
always receives at least `amount`.

The writer is the recipient but not the authority. If the writer could close
the vault, they could take the NOID as soon as it was funded, before the
committee confirmed it on the EVM side, and the holder could then also be
refunded there. The executor closes the vault only after the exercise is
`Settled` on the EVM side. If the exercise is refunded instead, the executor
never closes it, and the holder recovers the NOID at `deliver_by`.

## 4. EVM escrow (`contracts/evm/contracts/NoidOptions.sol`)

* **Units:** amounts are in μNOID. Lots are whole NOID, so
  `quote(amount, price) = amount / 1e6 × price` is exact. Prices are in USDT
  base units per NOID.
* **Positions:** ERC-1155 balances, token id = option id, transferable.
* **Option states:** `PendingCollateral` (calls only) → `Active` → `Closed`.
* **Exercise states:** `Pending` → `Settled`, or `Refunded` after
  `settleWindow`.
* **Committee:** an action executes when `threshold` distinct relayers attest
  the same `(tag, id, ref)`. A change to the committee bumps `relayerEpoch`,
  which voids partial attestations. Each attestation emits
  `Attested(action, tag, id, ref, relayer, count)`, so verifiers can see which
  Parano1d transaction the executor named.
* **Used references:** a Parano1d txid can settle only one call exercise or
  release (`usedNoidTxid`), enforced on chain as well as by each relayer.
* **Token decimals:** the contract is agnostic to USDT's decimals. Prices are
  in the token's base units. USDT has 6 decimals on Ethereum and Sepolia (and
  `MockUSDT`), but 18 on BSC; `suggestPremium` takes `usdtDecimals`.

| Flow | Who | Effect |
|---|---|---|
| `writeCall` | writer | Records terms (executor, settleHeight, vaultFee). The writer then funds the vault. |
| `confirmCollateral` | committee | The vault is funded with the exact terms and is final. The option becomes buyable, and a reserved bid is filled. |
| `writePut` | writer | Locks `strike × size` USDT. |
| `buy` | buyer | Pays the premium to the writer and mints the position. `maxPremium` guards against a premium change. |
| `postBid` | buyer | Escrows the premium. A writer fills it with matching terms (`bidId`). |
| `exerciseCall` | holder | Burns the position and escrows the strike. Gives the NOID recipient. |
| `confirmCallExercise(exId, noidTxid)` | committee | The NOID was delivered. The strike goes to the writer. The first attestation within `settleWindow` of the refund deadline extends that deadline once, so a delivery that is already on Parano1d cannot race a refund. |
| `requestPutExercise` | holder | Burns the position and fixes the delivery-vault terms (`deliverBy`). |
| `confirmPutExercise(exId, vaultAddr)` | committee | The delivery vault is funded and final. The strike goes to the holder. |
| `refundExercise` | anyone | After `deadline`: the position is re-minted, and for a call the strike is refunded. |
| `cancelBid` | buyer | An open bid at any time. A bid reserved by `writeCall` once the option has stayed `PendingCollateral` for more than `settleWindow`. |
| `withdrawUnsold` | writer | Put: the USDT comes back. Call: a release request (NOID back via the executor). |
| `reclaim` | writer | After expiry with nothing pending. Put: the rest of the USDT. Call: a request to close the vault early. |

## 5. Relayer (`relayer/`)

Each member runs next to its own Parano1d node. The contract RPC needs
local owner scope. Every tick the member does the following:

1. **Discover** new options, exercises and releases from EVM logs, after
   `EVM_CONFIRMATIONS`.
2. **Call collateral.** Recompute the vault address from EVM data with `pruv`
   and `createObject`. Require a live instance with at least the required
   funding, seen for 18 blocks. Require that the vault names *our* executor.
   Require `settleHeight` ≥ the height at `expiry + settleWindow`, estimated
   at 20 s blocks rather than the 30 s target, plus a margin. Then the writer
   cannot recover before deliveries settle, even if blocks run fast (§6).
3. **Put deliveries.** Recompute the delivery-vault address. Require funding
   ≥ `amount + vaultFee`, finality, and at least `minClaimBlocks` left for the
   executor to close it. Attest with the vault address as reference. A pending
   exercise stays attestable after its EVM deadline until someone refunds it.
   Once the exercise is `Settled`, the executor closes the funded instance to
   the writer, but never at or after `deliver_by`.
4. **Executor only: call deliveries and releases.** The executor processes one
   vault's calls strictly in order:
   * It previews the call and checks the authority, branch, fee ceiling and
     payout.
   * It **persists the reviewed txid before authorising**. After a lost
     response it waits for inclusion instead of building a second, different
     delivery. A call that is never included is rebuilt after
     `resubmitAfterBlocks`.
   * It does not start a delivery within `deliverySafetySeconds` of the
     holder's refund deadline.
   * It watches every vault it acts on, because a node retains calls only for
     watched vaults.
   * As soon as the call is included, it exports the portable receipt
     (`exportObjectReceipt`) and publishes it (`RECEIPTS_DIR`, served on
     `RECEIPTS_PORT`). Export needs the block body, which nodes keep for 42
     blocks, so it retries each tick within that window.
   * After 18 blocks it finds the canonical call that actually spent the vault
     input: first in its node's retained activity, otherwise by exporting and
     verifying a receipt for each txid it submitted. After a rebuild this may
     be the earlier submission. It checks that call's payout and attests that
     txid.
5. **Verifiers: deliveries.** A verifier reads the txid the executor attested
   and finds the call in its own node's retained receipts for the vault. A
   node retains calls only while it is online, so if this one missed the
   call, the verifier fetches the executor's published receipt
   (`RECEIPTS_URL`) and checks it with `verifyObjectReceipt` on its own node.
   The receipt authenticates itself, so the transport need not be trusted. It
   attests only if all of these hold: the call is canonical and final; it was
   authorised by the executor; it is on this option's vault (`code_id`,
   policy, `tag`); and it paid the exact recipient and amount. A txid can
   settle only one exercise.

## 6. Trust model

Enforced by Parano1d alone:
* A writer's NOID can only leave the vault in two ways: payouts by the
  executor, capped at `size` in total, or a return to the writer.
* Fees can never reduce the NOID owed to holders.
* The writer cannot pull collateral before `settle_height`.
* A put holder's delivery goes only to the writer, or back to the holder
  after `deliver_by`. Only the executor can send it to the writer.

Enforced by the EVM contract alone:
* USDT under puts and bids moves only according to the option's terms.
* Every unsettled exercise can be refunded after `settleWindow`.

Trusted, and the reason v2 has a committee:

| Risk | Mitigation now | Later |
|---|---|---|
| The executor pays a call vault's NOID to the wrong address (the vault allows any recipient so that positions are transferable). | Capped at `size` per vault. Verifiers refuse to attest it, so the writer is not paid the strike for it. The executor is a committee-chosen key. | Executor bond and slashing. A Parano1d multi-authority or threshold-signature path would remove the single key. |
| The executor withholds a settled put delivery from the writer. | It cannot redirect the NOID: the claim branch closes only to the writer. If it stalls, the holder recovers at `deliver_by` while the writer has already paid the strike. | Executor bond; a writer-callable path after a grace period, if Parano1d adds multiple claim authorities. |
| A committee majority confirms a put delivery that did not happen. | M-of-N, independent nodes, deterministic checks. | Bonds, more members. |
| The contract owner replaces the committee (`setCommittee`) or changes `settleWindow` / `vaultFeeCeiling`. | Owner key, used for the testnet only; a change of committee bumps the epoch and voids partial votes. | Timelock or multisig, then governance. |
| A verifier was offline when a call landed, so its node did not retain it. | The executor publishes portable receipts; verifiers check them with `verifyObjectReceipt`. | — |
| A delivery lands just before the holder's refund deadline. | The executor does not start within 2 h of the deadline; the first attestation extends the deadline once by `settleWindow`. The extension needs no extra vault time: it starts only after the delivery is final on Parano1d, and only collects the remaining votes on the EVM side. | — |
| Parano1d blocks run faster than 30 s, so `settleHeight` arrives before `expiry + settleWindow` and the writer recovers while holders can still exercise. | ASERT re-anchors every 6 blocks (half-life 180 s), so early blocks are never paid back and drift grows with time. The committee therefore estimates the floor at 20 s blocks (1.5× faster than target) plus 360 blocks. Writers don't wait the extra time: after expiry, `reclaim` has the executor close the vault early. Holders are never worse off: an exercise that cannot be delivered is refunded. | Monitor the observed block rate per option and warn writers or holders. |
| A put holder requests an exercise and never funds the delivery vault. | The writer's USDT for that amount is held until `deadline`; then anyone can refund it (the position is re-minted). It can only delay `reclaim` by at most `settleWindow`, because exercises close at expiry. | — |
| The committee stalls. | Exercises refund after `settleWindow`. Vaults return to the writer at `settle_height`, and to the holder at `deliver_by`. | — |

## 7. Parameters (defaults)

| Parameter | Default | Where |
|---|---|---|
| Finality | 18 blocks | relayer |
| `settleWindow` | 1 day | EVM config |
| `vaultFeeCeiling` | 0.1 NOID (deploy script default); calibrate with `previewObjectCall` | EVM config |
| Settle margin | 360 blocks (3 h) | relayer |
| Block time assumed for the settle-height floor | 20 s (target 30 s) | relayer, `cli heights` |
| Min executor close window (put) | 2,880 blocks (1 day) | relayer |
| Delivery safety before a refund deadline | 2 h | relayer |
| Rebuild a call that is not included after | 20 blocks | relayer |

## 8. Open items before mainnet use

* Run the full flow against a live Parano1d node: fund a vault, preview and
  call, check that `walletListObjectReceipts` on the initial opening lists the
  calls made on successor states, and that the receipt of a terminal close
  reports the payout to the claim recipient. Export and verify receipts
  between two nodes. Check Bearer-token auth and a zero fee in
  `walletFundObject`.
* Calibrate the real call fees and set `vaultFeeCeiling` to match.
* Confirm the SafeTrade public API path (`PriceFeed` URLs are configurable).
* Choose the EVM chain from SafeTrade's USDT networks. Sepolia and BSC
  testnet are configured; on a testnet, `MockUSDT` stands in for USDT.
* A UI (the build period) and an executor bond.

## 9. Roadmap

* **v1:** covered calls and cash-secured puts; listings; physical settlement;
  Pruv vaults; relayer.
* **v2 (in this code):** partial buys and exercises; transferable ERC-1155
  positions; bids (RFQ); an M-of-N committee with epoch-scoped attestations;
  premium guidance (Black–Scholes with realised volatility).
* **v3:** move the USDT leg onto Parano1d once a stable asset exists there, and
  remove the relayer:
  * USDT on EVM is secured by ECDSA, which is not quantum-safe. Parano1d's
    ownership is signatureless and post-quantum-oriented. A native,
    quantum-safe stablecoin would make both legs of every option quantum-safe.
  * The protocol features this needs:
    1. contract custody of native tokens;
    2. atomic calls that combine a contract input with other inputs, or an
       equivalent multi-asset escrow;
    3. ideally a threshold or multi-authority branch.

  These are proposals for the Parano1d developers, not app-level changes.

* **Quantum-safe custody (built, standalone):** `NoidVault` holds USDT on
  Sepolia that no ECDSA key can unlock: balances belong to NO1D addresses, the
  owner authorises with an `UnlockPermit` close, and the committee votes with
  hash-based signatures. Next, `NoidOptions` payouts credit the vault and its
  attestations move to the same committee. See [QUANTUM.md](QUANTUM.md).
