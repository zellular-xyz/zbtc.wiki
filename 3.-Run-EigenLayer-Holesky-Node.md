### Recommended Node Specifications

For running a ZBTC node, the [General Purpose - large](https://docs.eigenlayer.xyz/eigenlayer/operator-guides/eigenlayer-node-classes#general-purpose-eigenlayer-node-classes) with 2 vCPUs, 8 GB RAM and 5 Mbps network bandwidth is sufficient.

### Install Docker

Follow [these instructions](https://docs.docker.com/engine/install/#server) to install the latest docker version.

### Generate Keys

Follow [these instructions](https://docs.eigenlayer.xyz/eigenlayer/operator-guides/operator-installation#install-cli-using-binary) to install the `eigenlayer` cli to generate the `ECDSA` key file for your node:

```bash
eigenlayer operator keys create --key-type ecdsa zbtc

```

### Register the Operator
Follow the [EigenLayer Operator Guide](https://docs.eigenlayer.xyz/eigenlayer/operator-guides/operator-installation#fund-ecdsa-wallet) to fund your ECDSA wallet and register as an operator on EigenLayer core contracts.

ZBTC Holesky testnet operators need at least 1 Lido Staked Ether (stETH) delegated to them. Obtain Holesky testnet ethers from the [available faucets](https://docs.eigenlayer.xyz/eigenlayer/restaking-guides/restaking-user-guide/testnet/obtaining-testnet-eth-and-liquid-staking-tokens-lsts#obtain-holesky-eth-aka-holeth-via-a-faucet). Use the [Lido testnet staking dashboard](https://stake-holesky.testnet.fi/) to stake these ethers and receive Lido staking tokens. Restake these tokens on the [EigenLayer Holesky dashboard](https://holesky.eigenlayer.xyz/restake/stETH) and delegate them to your operator.

### Get docker-compose.yml

```bash
mkdir zbtc
cd zbtc
curl -o docker-compose.yml https://raw.githubusercontent.com/zellular-xyz/zbtc/main/docker-compose-pull.yml
```

### Setup Environment
Fetch the `.env.example` and save that as `.env` using the following command:

```bash
curl -o .env https://raw.githubusercontent.com/zellular-xyz/zbtc/main/.env.example
```

Then modify the `.env` file with the appropriate parameters:

```
ZSEQUENCER_BLS_KEY_FILE=~/.eigenlayer/operator_keys/zellular.bls.key.json
ZSEQUENCER_BLS_KEY_PASSWORD=[your password for bls key file]
ZSEQUENCER_ECDSA_KEY_FILE=~/.eigenlayer/operator_keys/zellular.ecdsa.key.json
ZSEQUENCER_ECDSA_KEY_PASSWORD=[your password for ecdsa key file]
ZSEQUENCER_REGISTER_SOCKET=[htttp://server-ip:port]
```

> [!NOTE] 
> The only required variables to set are:
> - path to ECDSA key file and its password
> - socket URL for registering the operator with ZBTC AVS on EigenLayer 

### Run the Node
```
docker compose up -d
```
 