# NOID Options

P2P **call and put options on NOID** (Parano1d), quoted and settled in USDT.
Buy them as insurance, or write them to earn the premium.

* **Covered calls:** the writer locks NOID in a Pruv contract on Parano1d.
* **Cash-secured puts:** the writer locks USDT on an EVM chain.
* **Physical settlement at expiry (European):** NOID is exchanged for USDT at
  the strike, so no price oracle and no liquidations are needed.
* **No ECDSA authority over the USDT:** accounts use hash-based keys, and
  settlement follows facts on Parano1d, claimed by bonded attesters that
  anyone can challenge.

Entry for the BEYONDQUANTUM Parano1d Global Hackathon, Finance & Payments
track.

## Status

**Design stage.** This repository holds the product and protocol design.
The code is built during the build period, 1–14 January 2027.

## Documents

| Document | Contents |
|---|---|
| [docs/DESIGN.md](docs/DESIGN.md) | Options venue: architecture, Pruv vaults, EVM escrow, relayer, trust model, parameters, roadmap |
| [docs/NO1D-AUTHORITY.md](docs/NO1D-AUTHORITY.md) | USD leg without ECDSA authority: hash-key accounts, European expiry, optimistic claims with bonds and slashing, path to a native stablecoin |
| [docs/QUANTUM.md](docs/QUANTUM.md) | Quantum-safe USDT custody on an EVM chain: why a committee and not a light client (gas measurements), limits |

## How it uses Parano1d

* Covered-call collateral and put deliveries are ABI 3 contracts written in
  Pruv, with claim and recovery branches bounded by block height.
* Every settlement step depends on a Parano1d fact (a funded vault, a
  delivery, a payout), checked against the user's own node and portable
  contract receipts.
* Owner addresses and the planned dispute game use Parano1d's Poseidon2b hash.

## Work before the build period

Before 1 January 2027 we wrote these design documents and built a private
prototype to check feasibility:
* Pruv vaults with native-execution tests
* an EVM escrow
* a relayer
* a Poseidon2b gas benchmark
* a UI mockup

The prototype is not in this repository. Any part of it reused during the
build period will be committed as a separate, labelled import and listed in
the submission.

Third-party work the design relies on: Parano1d (Apache-2.0) and OpenZeppelin
Contracts (MIT).
