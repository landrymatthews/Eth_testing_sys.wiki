Guide to deploying and interacting with smart contract using `geth`

1. run `truffle init` in an empty directory
2. create a `genesis.json` file as seen below and put `BCAI.sol` file into the newly created contract directory

```
{
  "config": {
    "chainId": 58342,
    "homesteadBlock": 0,
    "eip155Block": 0,
    "eip158Block": 0
  },
  "nonce": "0x0000000000000033",
  "timestamp": "0x0",
  "parentHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
  "gasLimit": "0x8000000000",
  "difficulty": "0x100",
  "mixhash": "0x0000000000000000000000000000000000000000000000000000000000000000",
  "coinbase": "0x3333333333333333333333333333333333333333",
  "alloc": {}
}
```

3. open terminal and `cd` into your truffle directory
4. run `geth --datadir ./ init genesis.json` 
5. run `geth --datadir . --networkid 58342 --rpc --bootnodes enode://51924e9f3d2c4688ccd73a5ee734ad09ea379eb003885489b7be9f8e623dde5d9a57b3013205b03c4a95641307703b393538b0bf8c9ede3603583ab5a672f90f@130.39.223.42:30301`
6. let this terminal continue to run, open new terminal and `cd` into truffle directory again
7. run `geth --rpc attach geth.ipc` to create an interactive geth console
8. open a third terminal, `cd` into the truffle directory and run `truffle migrate` and look for the output below
```
$ truffle migrate 
Using network 'development'.

Running migration: 1_initial_migration.js
  Replacing Migrations...
  ... 0xe4b29d90c29ada898bcbef1a81a35715463177df221c2d405abec504d0b78f1d
  Migrations: 0x52303fb7e0d20875a9a1c93c8e256ac056a8501b
Saving successful migration to network...
  ... 0x481bf9e34f56259f3dd83c4b47153cacf17bd1c1b7ea9ea2bf7011584a68f057
Saving artifacts...
Running migration: 2_deploy_contract.js
  Replacing TaskContract...
  ... 0xd84eb7f94b4320d2ebee2e0e35c978b08c830e2f27c34333ba47cf02c5903813
  TaskContract: 0x7d1b7564b58f0ee82021befa3e08cd7dfcdbfc93
Saving successful migration to network...
  ... 0xb207e79858b98f063511b31f3aa3e87834ae8d304c902799378b267fea0a2b7e
Saving artifacts...
```

