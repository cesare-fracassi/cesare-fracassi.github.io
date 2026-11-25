---
permalink: /data/
title: "Data"
author_profile: true
---

## Public Crypto Data

### [Ethereum PBS blocks](https://utexas.box.com/s/uu56c3bjug2qljufhnhy3zsbw2kc3llm)

Per-block classification of whether each Ethereum block was built through the MEV-Boost (PBS) auction or by the proposer directly, covering September 29, 2022 onward. One row per block: block number, PBS flag, builder address, and builder name. Single Parquet file (zstd-compressed, ~22 MB). License: CC BY 4.0, attribution required (inherited from the Xatu relay data). Build scripts, column definitions and known limitations: [github.com/cesare-fracassi/pbs_block](https://github.com/cesare-fracassi/pbs_block).

### [Ethereum Public Mempool](https://utexas.box.com/s/rgcuasufhaguicqxux6hwl7tpl7hwwv1)

For every transaction seen in the public mempool since November 2019, the time it was first seen and the time of the block that mined it, as one Parquet file per month. Build scripts, column definitions and known limitations: [github.com/cesare-fracassi/public_mempool](https://github.com/cesare-fracassi/public_mempool).
