Guide to deploying and interacting with smart contract using `geth`

1. run `truffle init` in an empty directory
2. create a `genesis.json` file as seen below and put your `contract.sol` file into the newly created contract directory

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

3. open terminal and `cd` into your truffle init directory
4. run `geth --datadir ./ init genesis.json` 
5. run `geth --datadir . --networkid 58342 --rpc --bootnodes enode://51924e9f3d2c4688ccd73a5ee734ad09ea379eb003885489b7be9f8e623dde5d9a57b3013205b03c4a95641307703b393538b0bf8c9ede3603583ab5a672f90f@130.39.223.42:30301`

