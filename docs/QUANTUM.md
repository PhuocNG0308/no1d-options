# NoidVault: USDT on an ECDSA chain that no ECDSA key can unlock

USDT lives on EVM chains, where every account is an ECDSA key. A large enough
quantum computer can recover an ECDSA private key from its public key. NO1D
(Parano1d) has no signatures to break: an output is spent with a
zero-knowledge proof of the owner's secret, and the chain is secured by hashes
(Poseidon2b) and recursive proofs.

`NoidVault` keeps USDT on Sepolia but takes every unlock decision away from
ECDSA keys. Unlocks are authorised on NO1D and relayed by a trusted M-of-N
committee that votes with hash-based signatures. The committee is the one
trust assumption: a quorum could vote without a permit (section 4).


* **Balances belong to NO1D addresses.** Deposits credit an `o1…` address,
  not an EVM account.
* **Only the owning NO1D address can authorise an unlock.** It does so with a
  Parano1d transaction: closing an `UnlockPermit` contract bound to the
  unlock's intent.
* **The committee that carries the permit to Sepolia votes with hash-based
  signatures** (WOTS+ under a Merkle tree, keccak256), never ECDSA.
* **No ECDSA key has authority.** There is no owner. A deposit only adds. An
  unlock's recipient and amount are fixed in the intent the NO1D owner
  authorised. Any account may submit a vote.

## 1. Flow

```
 Sepolia (ECDSA chain)                          Parano1d (NO1D)
 ─────────────────────                          ───────────────
 1. deposit(o1Owner, amount)        USDT is credited to the NO1D address
 2. requestUnlock(o1Owner,
      recipient, amount, expiry) ──► intent = keccak256(domain, chainId,
                                       vault, id, owner, recipient,
                                       amount, expiry)
                                    3. owner funds UnlockPermit(owner, intent,
                                       expiry, maxFee) and closes it
                                       (claim branch: only `owner`, a ZK
                                       spend; pays a few μNOID to `intent`)
 4. each member checks the close on its own Parano1d node (canonical,
    18 blocks final, authority = owner, before expiry, pays intent) and
    calls voteUnlock(id, permitTxid, member, WOTS signature)
 5. at the threshold: USDT goes to `recipient`; the permit tx is spent
```

CLI for the owner, run against the owner's own node:
`npm -w relayer run cli -- permit <unlockId> --fund`, then `--close`.

## 2. Why the committee, and not a light client: measured

The fully keyless design would verify Parano1d itself on Sepolia: headers
(PoW and difficulty), the transaction tree and the transaction. We measured
whether that is possible.

* Parano1d hashes everything with **Poseidon2b over GF(2^128)** (binary
  tower field, flat GCM basis): state width 4, x^7 S-box, 8 full + 58 partial
  rounds. One permutation needs 502 field multiplications and 180 squarings.
* The EVM has no carry-less multiply. Our Solidity/Yul port
  (`contracts/evm/contracts/research/Poseidon2bBench.sol`) reproduces
  Parano1d's own outputs bit for bit (vectors from
  `contracts/no1d/sim/examples/poseidon2b_vectors.rs`) and costs:

| | Gas |
|---|---|
| One GF(2^128) multiplication | 3,483 |
| One Poseidon2b permutation | 2,272,290 |
| One header: PoW digest + block id (16 permutations) | ≈ 36,000,000 |

* One permutation fits a transaction, so verification could be split across
  many transactions. The obstacle is cost, not a hard limit:
  * A proof needs at least 18 final headers: about 650M gas.
  * The difficulty must be checked too. ASERT re-anchors every 6 blocks, so a
    proof needs either a trusted checkpoint (a key again) or every header
    relayed continuously: 2,880 headers a day, about 100 billion gas a day.
  * Then the transaction-tree path and the transaction itself.
  * A port 4× faster than ours still costs about 9M gas per header.
* A SNARK wrapper (prove the light client off-chain, verify a Groth16/PLONK
  proof on Sepolia) would fit the gas. But those verifiers use elliptic-curve
  pairings, which a quantum computer breaks, so it would undo the point.

Conclusion: a keyless light client on Sepolia is possible in principle but
far too expensive to run. The authority stays on
NO1D (the owner's permit), and a committee carries the fact across. The
committee is a trust assumption (section 4), and its votes are quantum-safe.

## 3. Contracts

### NO1D: `contracts/no1d/unlock_permit.pruv` (0 of 16 instructions)

| Field | Value |
|---|---|
| params | `owner`, `intent` (32-byte keccak digest as an address), `expiry`, `max_fee` |
| claim branch (`height < expiry`) | authority **owner**; close only, to **intent** |
| recovery branch | authority owner; close only, to owner |

Putting `intent` in `claim_recipient` puts the full 256-bit digest into the
permit's address and into the call's receipt. The close burns the few μNOID
left after the fee: that is the price of an authorisation. After `expiry`
the owner can only take the NOID back, which authorises nothing. Checked with
`pruv check` and `pruv verify` (Z3). Six native-execution tests
(`contracts/no1d/sim/tests/permit.rs`) cover the binding of the intent, the
owner's close, a redirected close (`Recipient`), partial spends (`Policy`),
the late close and the fee ceiling.

### Sepolia: `contracts/evm/contracts/NoidVault.sol`

* `deposit(noid, amount)` and `requestUnlock(owner, recipient, amount,
  permitExpiry)` are open to anyone. Neither can move existing balances.
* `voteUnlock(id, permitTxid, member, sig)`: verifies the member's WOTS+
  signature over `voteMessage(unlockAction(id, permitTxid))`. That message is
  bound to the chain, the vault, the committee epoch, the unlock, its intent
  and the permit tx. At the threshold the vault transfers to `recipient`; if
  the owner's balance is short, it stays `Approved` until `release(id)`.
* One-time keys: each leaf of a member's tree is accepted once (`LeafUsed`).
  Each member votes once per action (`AlreadyVoted`). Each permit tx unlocks
  once (`PermitUsed`).
* `voteRotation(next, threshold, …)`: only the current quorum can replace the
  committee (for example when keys run out); old votes become void.
* About 310k gas for the vote that also releases (height-4 test keys).

### Signatures: `contracts/evm/contracts/pq/WotsMerkle.sol`, `relayer/src/pq/wots.ts`

WOTS+ with w = 16 (64 message digits plus a 3-digit checksum, 67 chains),
keccak256 with a per-member public seed and per-position tweaks, and a
Merkle tree of 2^h one-time keys (h = 10 by default: 1,024 votes per key,
about 20 s to build at relayer start). Security rests on keccak256 only;
Grover's algorithm leaves about 128-bit security. The TypeScript signer is
the reference; the Hardhat tests verify its signatures in Solidity.

## 4. What this does and does not claim

| Claim | Status |
|---|---|
| No ECDSA key can authorise a release of vault USDT | Yes. There is no owner or admin; the unlock path needs a quorum of hash-based votes over an intent that fixes the recipient and amount. |
| The authorisation comes from the NO1D owner | Yes, if the committee is honest: votes require the owner's permit close on Parano1d, checked on each member's own node. |
| Trustless, like a light client | **No.** A quorum of members could vote without a permit. Mitigation: M-of-N on independent nodes; the votes are public and attributable; bonds and slashing later. |
| Quantum-safe end to end | **Partly.** The votes and the NO1D authorisation are. USDT itself is an ECDSA-chain token: the recipient's EVM key, the USDT issuer and Sepolia's own consensus are outside the vault. The account that submits a vote only pays gas. |
| Live committee | Needed. If a quorum disappears, balances cannot be unlocked. That is deliberate: a timeout to an EVM address would be an ECDSA way out. |
| Tested against a live Parano1d node | **No.** Untested: whether a node relays a permit close that pays a few μNOID to the intent address, real permit fees, and `cli permit`. |

Operational rules for members:
* Persist the leaf before signing; never sign two messages with one leaf.
  The engine records `(leaf, message)` per unlock and reuses a leaf only to
  re-sign the identical message. Signatures in dropped or reverted
  transactions are public too, so the vault's `leafUsed` is not a complete
  record.
* **If a member loses its state file, it rotates to a new key.** The relayer
  refuses to start a key without saved state unless `PQ_START_LEAF` names a
  leaf that key never signed with (0 for a brand-new key).
* When nodes retained different closes, members converge on one: each vote
  emits `UnlockVoted(id, permitTxid, member)`, and a member first checks a
  close others voted for (its own retained calls, or `exportObjectReceipt` +
  `verifyObjectReceipt`). Only then does it fall back to the earliest close it
  saw itself.
* Members must be watching the permit when the owner closes it, because a
  node retains calls only for watched contracts. So request on Sepolia first,
  wait for the request to be confirmed, then fund and close the permit. If a
  close was missed, the owner can fund and close the same permit again.
* Rotate before a key runs out (the engine warns at 64 keys left).

## 5. Next steps

* **Options on the vault:** credit every `NoidOptions` payout (premiums,
  strikes, refunds, unsold put collateral) to the payee's NO1D address in the
  vault, and move the committee's option attestations onto the same
  hash-based quorum. Then no ECDSA key could release option collateral
  either.
* **Less trust in the bridge:** an optimistic design where a claimed permit
  can be challenged by an interactive fraud proof. That would need only one
  Poseidon2b step on-chain (about 2.3M gas, which fits), not a whole header
  chain.
* **Native:** a quantum-safe stablecoin on NO1D removes the EVM leg (the v3
  roadmap in DESIGN.md).
