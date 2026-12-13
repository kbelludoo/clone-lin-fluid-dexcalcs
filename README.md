# clone-lin-fluid-dexcalcs

Experimental **LIN** clone of Fluid `DexCalcs` withdrawal floor + borrow
ceiling leftover (uint64-scale).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [Instadapp/fluid-contracts-public](https://github.com/Instadapp/fluid-contracts-public) `404d73f91e6806f881f8dabeb30494f93f9e99b7`
  - `contracts/libraries/dexCalcs.sol` sha256 `d8373ea8a96a624a7015d8a7d23f01d9eaa66828d30d83ea1f7c240446387167` blob `63a25eb5f12d97ba1cae74d7f0efa3b4963d15c7`
  - License BUSL-1.1. This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_fluid_dexcalcs.lin`](src/lin_fluid_dexcalcs.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/fluid_dexcalcs_c11.c`](test/oracles/fluid_dexcalcs_c11.c)
- **Transpilable kernel:** [`test/oracles/fluid_dexcalcs_kernel.c`](test/oracles/fluid_dexcalcs_kernel.c)
- **Proofs (lin-open only):** `examples/fluid_dexcalcs/` and `make fluid-dexcalcs-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet uint256. Not a production Fluid DEX.

Named goldens (uint64-scale, `1e6 = 1.0` leftover of 1e18, `FOUR=10000` leftover of 1e4):

| id | inputs | result |
|---|---|---|
| wdraw 10% 60/100 s | supply=1e6 last=1e6 pct=1000 | **940000** stay-supplied |
| wdraw 10% full duration | elapsed>=duration | **900000** |
| deposit instant-expand | supply=2e6 newLimit=940000 | **1800000** |
| borrow 10% 60/100 s | borrow=5e5 last=5e5 | **530000** ceiling |
| borrow overtime cap | elapsed>>duration | **550000** |
| first borrow / base | borrow=0 | **100000** |
| hard max | borrow=4.9e6 | **5000000** |
| repay shrink | borrow=1e5 newLimit=530000 | **110000** |
| 30 bps of 10000 | pct=30 | **9970** |
| dust 9999@1bp | floors withdrawable 0 | **9999** |
| WAD / dur=0 / pct>10000 | | **ok=0** |

Supply / last / pct / duration / elapsed / base / hard-max are arguments
(Solidity uses packed `userSupplyData`/`userBorrowData`, `block.timestamp`, and `BigMathMinified`).
`1e18*10000` fail-closes while naive i64 wraps. Distinct from Fluid `calcExchangePrices` leftover.

## Reproduce proofs (in lin-open)

```
make fluid-dexcalcs-proof
```

## Not claimed

Packed uint256 / `block.timestamp` / `BigMathMinified` / X64 unpack / 1e73 unchecked.
LIN replacing Fluid, Instadapp, or the EVM. TVL or dollar savings. zk soundness.
Hidden DEX SLOADs. LiquidityCalcs.calcExchangePrices leftover (cloned separately).
