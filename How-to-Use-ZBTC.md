## Introduction

ZBTC is a decentralized bridge designed to connect the Bitcoin network with EVM-compatible chains. Hosted on [EigenLayer](https://www.eigenlayer.xyz/) and secured through restaking, ZBTC utilizes the [FROST](https://eprint.iacr.org/2020/852.pdf) protocol and Schnorr Threshold Signatures to ensure secure and efficient cross-chain transactions. This tutorial will guide you through using the PoC version of ZBTC on the EigenLayer Holesky testnet to bridge BTC from Bitcoin `testnet3` to the Ethereum Holesky test network and back.

## Get testnet Bitcoin

To test ZBTC, you'll need `testnet3` Bitcoin. Any wallet that supports `testnet3` can be used to obtain this Bitcoin. However, when depositing into ZBTC, your wallet must also support the `OP_RETURN` opcode to include the required data. [Electrum](https://electrum.org/#download) is a good option as it supports both `testnet3` and `OP_RETURN`.

> [!TIP]
> Run Electrum in testnet mode using `./run_electrum --testnet`.

After installing and running the wallet, you can get some testnet Bitcoin in your wallet address using the following faucets:

After installing and launching the wallet, you can obtain testnet Bitcoin by using the following faucets:

- [CoinFaucet](https://coinfaucet.eu/en/btc-testnet/)
- [BitcoinFaucet](https://bitcoinfaucet.uo1.net/)

> [!TIP]
> If the amount of testnet Bitcoin from the faucets is insufficient, you can also join the [Zellular Discord](https://discord.com/invite/zellular) and request additional `testnet3` BTC.
