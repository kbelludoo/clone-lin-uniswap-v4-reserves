# clone-lin-uniswap-v4-reserves

Experimental **LIN** clone of Uniswap v4 `CurrencyReserves` leftover
(uint64-scale sync / settle paid snapshot).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [Uniswap/v4-core](https://github.com/Uniswap/v4-core) `bea7f6d1c11cd5dc4f0d5151ffa37a1c239feee6`
  - `src/libraries/CurrencyReserves.sol` sha256 `b38f1d3807d90bbccb865c0d96caf1ef92d6df9b69adbbe43b1d12e1241523c9` blob `3a3309c3327e34ed8b77db68d3216a7447fce0f9` (BUSL-1.1)
  - `src/libraries/TransientStateLibrary.sol` sha256 `9835fca9df8b3f649def66835c5d7ee68de6a6cbe92bf255eb5d8b92a6a8d60e` blob `0544716b1787ad26348b2dc8df4721372a781e3d` (MIT)
  - This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_uniswap_v4_reserves.lin`](src/lin_uniswap_v4_reserves.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/uniswap_v4_reserves_c11.c`](test/oracles/uniswap_v4_reserves_c11.c)
- **Transpilable kernel:** [`test/oracles/uniswap_v4_reserves_kernel.c`](test/oracles/uniswap_v4_reserves_kernel.c)
- **Proofs (lin-open only):** `examples/uniswap_v4_reserves/` and `make uniswap-v4-reserves-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet uint256/tload/exttload/address. Not a production Uniswap v4 PoolManager.

Named goldens (uint64-scale leftover of sync/settle paid):

| id | inputs | result |
|---|---|---|
| get_currency(1,10000) | leftover of getSyncedCurrency | **1** |
| get_reserves(1,10000) | leftover of TSL getSyncedReserves | **10000** |
| get_reserves(0,10000) | leftover of native isAddressZero zeroing | **0** |
| get_reserves_raw(0,10000) | leftover of slot not cleared | **10000** |
| paid(11000,10000) | leftover of 1000-in | **1000** |
| paid(10997,10000) | leftover of 997-in | **997** |
| paid underflow | leftover of wrapping sub | **ok=0** |
| reset currency / raw reserves | leftover of resetCurrency | **0** / **10000** |
| settle_native(1000) | leftover of ETH settle | **1000** |
| WAD currency | leftover of address | **ok=0** |
| WAD reserves | leftover of ERC20 balance | **ok=1** |

Currency and reserves are function arguments (Solidity uses Yul tload/tstore of keccak slots).
Distinct from CurrencyDelta leftover (pack + signed apply of the delta) and
NonzeroDeltaCount leftover (open-delta count).

## Reproduce proofs (in lin-open)

```
make uniswap-v4-reserves-proof
```

## Not claimed

uint256 / bytes32 / tload / tstore / exttload / keccak256 / address / Yul wrapping add/sub.
LIN replacing Uniswap or the EVM. TVL or dollar savings. zk soundness.
CurrencyDelta leftover and NonzeroDeltaCount leftover (cloned separately).
