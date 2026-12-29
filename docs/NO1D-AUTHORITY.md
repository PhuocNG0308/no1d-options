# NO1D-authorised options: the USD leg today and a native stablecoin later

Goal: a writer can lock USDT to sell a put, and a buyer can pay USDT for a
call, without any ECDSA key having authority over that USDT. Settlement
follows what happened on NO1D. Later, when NO1D has a native stablecoin, the
USD leg moves there.

Status: design, revised 2026-12-29. Nothing here is implemented beyond what
`NoidVault` already does.

## 1. Rules

1. **No ECDSA authority.** No ECDSA key (owner, writer, buyer, admin) can
   move USDT, collateral or positions. An EVM account only pays gas.
2. **Owners act with hash-based keys.** Every account is controlled by a
   WOTS+/Merkle key (keccak), so owner actions need no committee and no wait.
3. **NO1D facts are claimed optimistically.** A bonded attester claims a NO1D
   fact. Anyone can challenge it within a window. Faults are slashed, and
   honest work is paid.
4. **European expiry.** Options are exercised only at expiry, on a fixed
   schedule. All cross-chain work happens in one planned settlement window.

## 2. Findings that decide the shape

Checked in the Parano1d source (`ignotusnemo/parano1d`, head `6a483f5`,
9 Dec 2026, same as `.deps/`) and docs.parano1d.org.

| Fact | Consequence |
|---|---|
| ABI 3 contracts hold **NOID only**: 16 instructions, no hash opcode, no oracle, no cross-contract call (`docs/contracts/core.md`). | The USD leg cannot live on NO1D yet. |
| Native fungible tokens come only from the launchpad: **fixed supply, no mint, no creator withdrawal**, 60% sold on a bonding curve and 40% locked in a DEX pool (`docs/protocol/native-finance.md`, `docs/wallet/tokens.md`). | No backed or bridged stablecoin can be issued on NO1D today. |
| An owner address is one Poseidon2b permutation, `Addr(s) = P([s0, s1, IV_ADDRFIX])[..2]` (`noid_gkr/src/wallet_authorization.rs`). Our Solidity permutation is bit-exact and costs **2.27M gas**. | One NO1D hash fits in one EVM transaction. |
| A NO1D claim is a ZK proof, so a secret is never revealed on NO1D. | Hash locks do not fit options (section 7). |
| The EVM cannot see NO1D. A light client costs about 36M gas per header (QUANTUM.md §2). | Someone must carry NO1D facts across, so the design makes that someone bonded and challengeable. |
| Block **validity** lives in a recursive proof of about 1.1 MB. Headers (212 bytes) carry the PoW, `tx_root` and `state_root`. A receipt is an 8-level path to `tx_root` (`docs/protocol/blocks.md`, `security-model.md`, `concepts/receipts.md`). | An on-chain dispute game can check PoW and inclusion, but not validity (section 5). |

## 3. Accounts and owner actions

* **Ledger keyed by key root.** One EVM contract, `NoidOptionsVault` (merging
  `NoidOptions` into `NoidVault`), keeps USDT balances, locked collateral and
  positions per account. An account is identified by its WOTS+/Merkle root.
  No ERC-1155, no `msg.sender` checks, no `Ownable`.
* **NO1D address per account.** Each account declares the `o1…` address it
  uses on NO1D: where call NOID is paid and where put deliveries come from.
  The contract cannot check that a root and an `o1` address share an owner.
  The client can derive the WOTS seed from the NO1D wallet secret, so one
  backup covers both, but that link is not proved on-chain.
* **Deposits add only.** Anyone can deposit USDT for an account.
* **Every owner action is signed by the account's hash key:**
  * write a put
  * buy (pay the premium)
  * declare an exercise
  * transfer a position
  * withdraw
  * rotate the key

  An action is one EVM transaction of about 300k gas, with no committee and
  no NO1D round trip.
* **Leaf discipline.** The contract accepts leaf `n` only once per account.
  The client must never sign two different messages with one leaf, even after
  a transaction is dropped: it re-sends the same signed message instead.
* **Plain statement.** Owner actions are authorised by a quantum-safe key, not
  by a NO1D transaction. What depends on the NO1D chain is settlement: whether
  NOID was delivered or paid.

## 4. European expiry and the settlement window

Options expire on a fixed weekly schedule, for example Friday 08:00 UTC, so
liquidity and settlement are batched.

```
 trading ─────────────┤ T (expiry)
                      ├─ exercise window (1 h): holders declare
                      │    call: strike locked from the holder's balance
                      │    put : holder funds PutDelivery on NO1D
                      ├─ NO1D finality (18 blocks)
                      ├─ attester claims the facts
                      ├─ challenge window (2 h)
                      ├─ worst-case dispute (24 h)
                      └─ settle / refund
 NO1D deadlines (deliver_by, settle_height) are fixed at write time to cover
 all of the above, at a fast-block floor (20 s blocks) plus margin.
```

Why European:

* **One fixed schedule.** NO1D heights cannot be extended from the EVM side.
  With a known expiry, every NO1D deadline is set once, at write time, and
  covers the challenge and dispute windows. Today's per-exercise deadline
  extension disappears.
* **Fewer cross-chain events.** Each option has one exercise round, and the
  claims for an expiry can be batched.
* **Pricing matches.** The premium suggestion already uses Black–Scholes,
  which prices European options. NOID pays no yield, so an American call is
  worth no more than a European one, and the early-exercise value of a short
  put is small.
* **Exit before expiry.** Holders keep it through position transfers and
  bids (RFQ).
* **Precedent.** Most crypto options venues use European expiry.

Exercise stays physical and voluntary: a holder who wants to exercise
declares it and delivers. There is no automatic exercise, because that would
need a price oracle.

## 5. Optimistic NO1D facts

The facts that need to cross are:
* covered-call vault funded
* call NOID paid to the holder
* put delivery funded

For each, an **attester** posts a claim with a bond; the claim cites the
NO1D transaction and its receipt. The claim becomes final after the
challenge window unless someone challenges it.

### Who decides

| Fault | Decided by | Trust |
|---|---|---|
| **Equivocation**: one attester signs two different facts for the same slot, or reuses a WOTS leaf. | The EVM contract, from the two signatures. | None. |
| **False fact**: the cited NO1D transaction is not in the canonical chain, or pays something else. | **Build period:** the hash-vote committee (`PQCommittee`), M-of-N, as arbiter. | The committee. That is the same trust as today, but the committee only acts on disputes. |
| | **Roadmap:** an on-chain dispute game (section 8). | PoW only. See the caveat below. |

If the arbiter does not answer by the dispute deadline, nothing settles.
Both legs refund: USDT returns to its owner's balance, and NOID recovers at
its NO1D deadline. Both bonds are returned, since no fault was proven.

### Economics

| Parameter | Proposal | Why |
|---|---|---|
| Attester bond | Not less than the total value of its unfinalised claims, held in USDT under the attester's hash key. | A false claim can steal at most the claim's value, and the slash covers it. NO1D contracts cannot read the EVM, so NOID bonds could not be slashed. |
| Unbonding delay | 7 days, longer than the challenge window plus the worst-case dispute. | An attester cannot exit before being slashed. |
| Attester reward | A fixed fee per finalised fact, paid by the user who triggers it (lister, exerciser). | Honest work earns money even when nobody cheats. |
| Challenger bond | 10% of the claim's value, with a fixed minimum. | A challenge delays settlement, so it must cost something. A put writer who challenges a true delivery to stall loses this bond. |
| Slash split | 50% to the winning side (the challenger, or the attester and the delayed party), 50% burned. | Rewards watchers. Burning makes self-challenge unprofitable. |
| Equivocation slash | The whole bond, 50% to the reporter. | Provable on-chain by anyone. |
| Value cap per claim | Fixed at deploy, raised over time. | Limits the damage while the arbiter is a committee and the game is PoW-only. |

### Who watches

The party a false claim would hurt is the natural watcher:
* the put **writer** watches deliveries to them
* the call **holder** watches the NOID paid to them

Their relayer or CLI does this from their own node, or delegates it to a
watcher service. Anyone may challenge, and the challenger earns the slash
share. A listing claim (covered-call vault funded) has no natural watcher.
So a new listing cannot be bought until its challenge window has passed, and
the UI shows a "verified on your node" badge for buyers who run a node.

The NO1D-side executor (it pays NOID out of call vaults) posts the same kind
of bond. A wrong payout is a false fact, challengeable in the same way.

## 6. What this claims

| Claim | Status |
|---|---|
| No ECDSA key can move USDT, collateral or positions | Yes, once the merge is done. Today `NoidOptions` uses EVM accounts. |
| Owner actions are quantum-safe | Yes: WOTS+/Merkle over keccak. They are authorised by a hash key, not by a NO1D transaction. |
| Settlement follows NO1D | Yes, under optimistic claims. False claims are caught if one watcher is honest and the arbiter is honest. |
| Trustless | No. In the build period, disputes go to an M-of-N committee. With the future game, security is PoW-only and capped (section 8). |
| Quantum-safe end to end | Partly. USDT itself, its issuer's keys and the EVM chain's consensus are classical. |
| Liveness | If no attester posts, settlement refunds both legs. Free balances can always be withdrawn with the owner's key. |

## 7. Hash locks: evaluated, not adopted

A hash lock checks `Addr(s)` on the EVM side, but only the party who receives
on the EVM side can hold `s`:

* **Calls:** the writer would hold `s` and could refuse to reveal it when the
  call is in the money.
* **Puts:** the holder holds `s`, but the pre-locked USDT still needs
  confirmation that the delivery exists, so trust only moves.

Hash locks suit spot swaps. They are not used here.

## 8. Roadmap

### v2.5: on-chain dispute game (research)

Disputes would be resolved by the EVM contract instead of the committee,
through interactive bisection. The asserter commits to a header chain from a
checkpoint to the claim plus 18 blocks, the receipt path and the transaction
data. A challenger bisects to one step, and the contract executes that step.

* **Step types, each one transaction:**
  * one Poseidon2b permutation (2.27M gas): PoW sponge, block ID, tree node,
    transaction ID
  * the 256-bit target comparison
  * one ASERT target derivation from the anchor
  * one field of transaction parsing
* **Checkpoint:** itself an optimistic claim, renewed by bonded attesters.
* **Fork choice:** a challenger can answer with a competing header chain
  that has more cumulative work.
* **Caveat:** headers do not prove validity; the 1.1 MB recursive proof does.
  A fork of 18 headers with real PoW but an invalid transition would pass the
  game. Its security is the cost of 18 blocks of PoW, and No1d Swap reports
  one producer at 52–82% of blocks (Nov 2026). Keep a value cap per claim,
  and keep the committee as arbiter above that cap.

### v3: native stablecoin

It needs three things from the Parano1d protocol or an issuer, none of which
exists today:
1. A token profile with issuer mint and burn (ideally threshold-controlled),
   or a stablecoin issued natively by a real issuer.
2. Contract custody of native tokens (ABI 3 holds NOID only).
3. Atomic calls that combine a contract input with token inputs, or an
   equivalent multi-asset escrow.

**Migration:**
* Each account binds its root to its `o1` address with one claim, which
  costs nothing extra if done at the first deposit.
* New expiries use the native USD leg; open EVM-leg expiries settle on
  schedule.
* Balances are withdrawn, or redeemed into the native coin.
* The vault, attesters and committee then retire, and both legs of every
  option are on NO1D.

## 9. Build-period work (1–14 January)

1. `NoidOptionsVault`: hash-key accounts, the actions in section 3, and
   European expiry with the window in section 4.
2. Optimistic facts: claims, bonds, challenges, slashing (equivocation
   on-chain, false facts by `PQCommittee`), rewards, refund on silence.
3. Relayer: attester mode and watcher mode. CLI: key and leaf management,
   signed actions.
4. UI: weekly expiries, an exercise-window banner, and claim and challenge
   status.
5. Tests, a Sepolia deployment, and the live-node checks in DESIGN §8.
