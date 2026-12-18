# Ethereum Classic mainnet metadata

This repository contains chain metadata, configuration parameters and genesis information for the Ethereum Classic mainnet.

### Metadata

* Chain ID: `61`
* Network ID: `1`
* Consensus: proof of work. Ethash up to block 11,699,999, Etchash ([ECIP-1099](https://ecips.ethereumclassic.org/ECIPs/ecip-1099)) from block 11,700,000.
* Genesis: block 0, shared with Ethereum.
  * Hash: `0xd4e56740f876aef8c010b86a40d5f56745a118d0906a34e69aec8c0db1cb8fa3`
* DAO fork: not applied. Ethereum Classic keeps block 1,920,000 without the irregular state change:
  * Hash: `0x94365e3a8c0b35089c1d1195081fe7489b528a84b22199c916180db8b28ade7f`

### Forks

| Fork | Block | Specification |
| --- | ---: | --- |
| Frontier | 0 | |
| Homestead | 1,150,000 | [EIP-606](https://eips.ethereum.org/EIPS/eip-606) |
| Gas Reprice | 2,500,000 | [ECIP-1015](https://ecips.ethereumclassic.org/ECIPs/ecip-1015) |
| Die Hard | 3,000,000 | [ECIP-1010](https://ecips.ethereumclassic.org/ECIPs/ecip-1010), [EIP-155](https://eips.ethereum.org/EIPS/eip-155), [EIP-160](https://eips.ethereum.org/EIPS/eip-160) |
| Gotham | 5,000,000 | [ECIP-1017](https://ecips.ethereumclassic.org/ECIPs/ecip-1017), [ECIP-1039](https://ecips.ethereumclassic.org/ECIPs/ecip-1039) |
| Defuse Difficulty Bomb | 5,900,000 | [ECIP-1041](https://ecips.ethereumclassic.org/ECIPs/ecip-1041) |
| Atlantis | 8,772,000 | [ECIP-1054](https://ecips.ethereumclassic.org/ECIPs/ecip-1054) |
| Agharta | 9,573,000 | [ECIP-1056](https://ecips.ethereumclassic.org/ECIPs/ecip-1056) |
| Phoenix | 10,500,839 | [ECIP-1088](https://ecips.ethereumclassic.org/ECIPs/ecip-1088) |
| Thanos | 11,700,000 | [ECIP-1099](https://ecips.ethereumclassic.org/ECIPs/ecip-1099) |
| Magneto | 13,189,133 | [ECIP-1103](https://ecips.ethereumclassic.org/ECIPs/ecip-1103) |
| Mystique | 14,525,000 | [ECIP-1104](https://ecips.ethereumclassic.org/ECIPs/ecip-1104) |
| Spiral | 19,250,000 | [ECIP-1109](https://ecips.ethereumclassic.org/ECIPs/ecip-1109) |

Other parameters:

* Monetary policy ([ECIP-1017](https://ecips.ethereumclassic.org/ECIPs/ecip-1017)): eras of 5,000,000 blocks, from block 5,000,000.

### Files

* [`metadata/genesis.json`](metadata/genesis.json): the genesis block and the fork blocks, in the [Ethereum Classic genesis file format](https://github.com/etc-clients#ethereum-classic-genesis-file-format).
* [`metadata/enodes.yaml`](metadata/enodes.yaml): bootnodes.
* [`metadata/enrtree.txt`](metadata/enrtree.txt): the node list for DNS discovery ([EIP-1459](https://eips.ethereum.org/EIPS/eip-1459)).

The fork blocks are the same in the [Ethereum Classic execution specs](https://github.com/classix-dev/ethereum-classic-execution-specs).

## License

CC0 1.0 Universal. See [`LICENSE`](./LICENSE).
