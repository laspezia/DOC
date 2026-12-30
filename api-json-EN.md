# The node by JSON-RPC

[По-русски](api-json-RU.md)

`POST` to `http://127.0.0.1:33712/json_rpc`, JSON-RPC 2.0. The port, the password and the questions that have addresses of their own are in
[api-http-EN.md](api-http-EN.md). The examples are answers of a real node of build 787.

    curl http://127.0.0.1:33712/json_rpc -d '{"jsonrpc":"2.0","id":"test","method":"getblockcount","params":{}}'

- Sums are whole numbers of the smallest units, 1 SLD is 1 000 000 of them.
- Blocks are numbered from 0.
- `id` comes back as it was.

If something is wrong, there is `error` instead of `result`:

```
{
	"error": {
		"code": -2,
		"message": "To big height: 99999999, current blockchain height = 14372542"
	},
	"id": "test",
	"jsonrpc": "2.0"
}
```

| Code | |
|---|---|
| -32700 | this is not JSON |
| -32600 | there is no `method` |
| -32601 | there is no such method |
| -32602 | wrong parameters |
| -32603 | the node has failed, `message` tells how |
| -1 | a parameter is wrong, or there is no such payment |
| -2 | there is no block with such a number yet |
| -3 | `reserve_size` is more than 255 |
| -4 | wrong address |
| -5 | the node could not do it, for example there is no block with such a hash |
| -6 | this is not a block |
| -7 | the block is not accepted: it is wrong or late |
| -9 | the node has not caught up with the network, or has no neighbours. Only `getblockcount`, `getcurrencyid` and `get_blockchain_settings` are answered while it is catching up |

## getblockcount

How many blocks the node has. The last one has the number `count` - 1.

```
{
	"jsonrpc": "2.0",
	"id": "test",
	"method": "getblockcount",
	"params": {}
}
```

```
{
	"id": "test",
	"jsonrpc": "2.0",
	"result": {
		"count": 14372542,
		"status": "OK"
	}
}
```

## getblockhash

The hash of a block by its number.

```
{
	"jsonrpc": "2.0",
	"id": "test",
	"method": "getblockhash",
	"params": [12345]
}
```

```
{
	"id": "test",
	"jsonrpc": "2.0",
	"result": "21eac691daa478dbbc3f941db0c8d5213db37035307258a164e0aa167c8b93ee"
}
```

## getlastblockheader

The last block, without its payments.

```
{
	"jsonrpc": "2.0",
	"id": "test",
	"method": "getlastblockheader"
}
```

```
{
	"id": "test",
	"jsonrpc": "2.0",
	"result": {
		"block_header": {
			"depth": 0,
			"difficulty": 96120,
			"hash": "f6a19e5de1817069acaacf013795f6c25ccea3e9730c27d961e8fcd9f43b945a",
			"height": 14372541,
			"major_version": 4,
			"minor_version": 0,
			"nonce": 829445048,
			"orphan_status": false,
			"prev_hash": "6600d30079f9f8a75ced8f9613833a5935e71d98f525e51428351fc70002095b",
			"reward": 1000000,
			"timestamp": 1798628800
		},
		"status": "OK"
	}
}
```

| Field | |
|---|---|
| `height`, `depth` | the number of the block and how many blocks stand on it |
| `hash`, `prev_hash` | of this block and of the one before it |
| `major_version`, `minor_version` | the version of the rules: 5 from block 14 500 000 on, 4 before |
| `timestamp` | when it was made, seconds since 1970 by the clock of its miner |
| `difficulty` | so many hashes it took on average |
| `nonce` | the number the miner was looking for |
| `reward` | what the miner has got, with the fees |
| `orphan_status` | `true` - the block is of another branch, not of the chain |

## getblockheaderbyhash

The same for the block with this hash. The answer has the same form.

```
{
	"jsonrpc": "2.0",
	"id": "test",
	"method": "getblockheaderbyhash",
	"params": {
		"hash": "21eac691daa478dbbc3f941db0c8d5213db37035307258a164e0aa167c8b93ee"
	}
}
```

## getblockheaderbyheight

The same for the block with this number.

```
{
	"jsonrpc": "2.0",
	"id": "test",
	"method": "getblockheaderbyheight",
	"params": {
		"height": 12345
	}
}
```

## blocks_list_json

This block and 30 before it, from the newest one down.

```
{
	"jsonrpc": "2.0",
	"id": "test",
	"method": "blocks_list_json",
	"params": {
		"height": 12345
	}
}
```

```
{
	"id": "test",
	"jsonrpc": "2.0",
	"result": {
		"blocks": [
			{
				"cumul_size": 198,
				"difficulty": 12180680,
				"hash": "21eac691daa478dbbc3f941db0c8d5213db37035307258a164e0aa167c8b93ee",
				"height": 12345,
				"timestamp": 1510151512,
				"tx_count": 1
			},
			...,
			{
				"cumul_size": 198,
				"difficulty": 11143280,
				"hash": "969fb7516d5dd1f3acc88b49e1fdf5282c36d8c09fed2df89f08ef400c314ca9",
				"height": 12315,
				"timestamp": 1510148973,
				"tx_count": 1
			}
		],
		"status": "OK"
	}
}
```

| Field | |
|---|---|
| `cumul_size` | how many bytes the block takes with all its payments |
| `tx_count` | how many payments there are, the one to the miner too |

## block_json

Everything about a block. Besides the fields of `getlastblockheader` there are

| Field | |
|---|---|
| `transactions` | the payments, the one to the miner is the first: `hash`, `amount_out` - how much it gives out, `fee`, `size` in bytes |
| `baseReward`, `totalFeeAmount` | the reward itself and the fees of all the payments |
| `blockSize`, `transactionsCumulativeSize` | the size of the whole block and of its payments, bytes |
| `sizeMedian`, `effectiveSizeMedian`, `penalty` | the usual size of the last blocks, up to what size nothing is taken from the reward, and what part of it is taken for a bigger one |
| `alreadyGeneratedCoins`, `alreadyGeneratedTransactions` | how many coins there are after this block, and how many payments there have been, the ones to miners too |

```
{
	"jsonrpc": "2.0",
	"id": "test",
	"method": "block_json",
	"params": {
		"hash": "eec31658c8fea93ee4e6ff8f7df224c841988e32ea8b0ab066f8a23c66ecb427"
	}
}
```

```
{
	"id": "test",
	"jsonrpc": "2.0",
	"result": {
		"block": {
			"alreadyGeneratedCoins": "101953400000000",
			"alreadyGeneratedTransactions": 38118,
			"baseReward": 100000000,
			"blockSize": 16942,
			"depth": 14334501,
			"difficulty": 1261944,
			"effectiveSizeMedian": 1048576,
			"hash": "eec31658c8fea93ee4e6ff8f7df224c841988e32ea8b0ab066f8a23c66ecb427",
			"height": 38040,
			"major_version": 4,
			"minor_version": 0,
			"nonce": 1408307607,
			"orphan_status": false,
			"penalty": 0,
			"prev_hash": "7ebd8f5f77b1ea3d555ef3dc09c2c6b5873402f5b57e91b591fa2487ddd5f621",
			"reward": 100000001,
			"sizeMedian": 81,
			"timestamp": 1511786527,
			"totalFeeAmount": 1,
			"transactions": [
				{
					"amount_out": 100000001,
					"fee": 0,
					"hash": "756624eb27c53e373e5360f8d4b1c43b5eb4f01fa5b675d8b55fa7a5c5938279",
					"size": 115
				},
				{
					"amount_out": 10009099899,
					"fee": 1,
					"hash": "8ce7157a2fbbf6e4a80d61fe7140860871f62705e36608420b487c8b9ef183e1",
					"size": 16676
				}
			],
			"transactionsCumulativeSize": 16791
		},
		"status": "OK"
	}
}
```

## transaction_json

Everything about a payment that is in the chain. Those that wait for a block are in `transactions_pool_json`.

```
{
	"jsonrpc": "2.0",
	"id": "test",
	"method": "transaction_json",
	"params": {
		"hash": "a8da678bfb714c2120e56765e62e64773950df4214243f966c98bf640cc9b369"
	}
}
```

```
{
	"id": "test",
	"jsonrpc": "2.0",
	"result": {
		"block": {
			"cumul_size": 1538,
			"difficulty": 2547640,
			"hash": "366753e100a4a8ea94cc7271aef91c59ef68007a65b9b8d9b979ef30f8cee140",
			"height": 38355,
			"timestamp": 1511792593,
			"tx_count": 2
		},
		"status": "OK",
		"tx": {
			"": "9afae5edddb58eb4e19c9b6b2fd4a437...",
			"extra": "01255d033112908b41a1127ce1b0b71474ffe54a2ced24e5868d1b94f943dea9f3",
			"unlock_time": 0,
			"version": 1,
			"vin": [
				{
					"type": "02",
					"value": {
						"amount": 100000000,
						"k_image": "c8e81be49be2124af1d4d901f704bb5ef8090cd861edeb88a058b9e5f3306e87",
						"key_offsets": [
							3661,
							29261
						]
					}
				},
				...
			],
			"vout": [
				{
					"amount": 9,
					"target": {
						"data": {
							"key": "36a37f16ef559bfcb3d5906dc4e0859f1ab8a0cc770302fc5e2629f2c8ad2bd9"
						},
						"type": "02"
					}
				},
				...
			]
		},
		"txDetails": {
			"amount_out": 500089999,
			"fee": 1,
			"hash": "a8da678bfb714c2120e56765e62e64773950df4214243f966c98bf640cc9b369",
			"mixin": 2,
			"paymentId": "",
			"size": 1272
		}
	}
}
```

| Field | |
|---|---|
| `block` | the block it is in |
| `tx.vin` | what is spent. Type `02`: `key_offsets` are the numbers of the coins of this amount among which the real one hides, each one counted from the one before; `k_image` does not let it be spent again. Type `ff`: new coins, the reward |
| `tx.vout` | what is made: an amount and a one-time key. Nobody but the receiver knows whose they are |
| `tx.unlock_time` | before this block (a small number) or this time (a big one) the coins cannot be spent |
| `tx.""` | the signatures, the field has no name |
| `txDetails.mixin` | among how many coins the real one hides, 0 for a reward |
| `txDetails.paymentId` | the payment ID if there is one |

## transactions_pool_json

The payments that wait for a block.

```
{
	"jsonrpc": "2.0",
	"id": "test",
	"method": "transactions_pool_json",
	"params": {}
}
```

```
{
	"id": "test",
	"jsonrpc": "2.0",
	"result": {
		"status": "OK",
		"transactions": [
			{
				"amount_out": 10090999897,
				"fee": 1,
				"hash": "c1332894011b59b0f3593c7c0653805ac4c6f08922d33d59a5d5932f77fb4aff",
				"size": 17528
			}
		]
	}
}
```

## get_blockchain_settings

The numbers of the coin. The fields that are empty or 0 have no meaning here, they are kept for programs that expect them.

```
{
	"jsonrpc": "2.0",
	"id": "test",
	"method": "get_blockchain_settings",
	"params": {}
}
```

```
{
	"id": "test",
	"jsonrpc": "2.0",
	"result": {
		"base_coin": {
			"git": "https://github.com/laspezia/sld.git",
			"name": "soldo"
		},
		"core": {
			"CHECKPOINTS": [],
			"CRYPTONOTE_COIN_VERSION": 0,
			"CRYPTONOTE_DISPLAY_DECIMAL_POINT": 6,
			"CRYPTONOTE_MINED_MONEY_UNLOCK_WINDOW": 18,
			"CRYPTONOTE_NAME": "",
			"CRYPTONOTE_NETWORK": "",
			"CRYPTONOTE_PUBLIC_ADDRESS_BASE58_PREFIX": 117,
			"DEFAULT_DUST_THRESHOLD": 10000,
			"DIFFICULTY_TARGET": 20,
			"EMISSION_SPEED_FACTOR": 0,
			"EXPECTED_NUMBER_OF_BLOCKS_PER_DAY": 4320,
			"GENESIS_BLOCK_REWARD": "",
			"GENESIS_COINBASE_TX_HEX": "010101ff00002101f0c11cb027ca12cb2b52d82bbe1851432ca1aabc5362375cddfb1c9606a8d135",
			"MANDATORY_MIXIN_BLOCK_VERSION": 0,
			"MANDATORY_TRANSACTION": 0,
			"MAX_BLOCK_SIZE_INITIAL": 4194304,
			"MINIMUM_FEE": 1,
			"MIN_MIXIN": 0,
			"MIXIN_START_HEIGHT": 0,
			"MONEY_SUPPLY": "18446744073709551615",
			"P2P_DEFAULT_PORT": 33711,
			"RPC_DEFAULT_PORT": 33712,
			"SEED_NODES": [],
			"TAIL_EMISSION_REWARD": 0
		},
		"extensions": [],
		"status": "OK"
	}
}
```

| Field | |
|---|---|
| `DIFFICULTY_TARGET`, `EXPECTED_NUMBER_OF_BLOCKS_PER_DAY` | seconds between blocks and how many blocks a day that makes: 20 and 4320 before block 14 500 000, 120 and 720 from it on |
| `CRYPTONOTE_MINED_MONEY_UNLOCK_WINDOW` | after how many blocks a reward can be spent: 18 before, 12 after |
| `CRYPTONOTE_DISPLAY_DECIMAL_POINT` | digits after the point |
| `MINIMUM_FEE`, `DEFAULT_DUST_THRESHOLD` | the least fee, and the change that is so small that it goes to the miner |

## getcurrencyid

The hash of the very first block: whether this is a node of Soldo.

```
{
	"jsonrpc": "2.0",
	"id": "test",
	"method": "getcurrencyid"
}
```

```
{
	"id": "test",
	"jsonrpc": "2.0",
	"result": {
		"currency_id_blob": "f7657c92a306c22f1546beb2d1819c9b85696d1ba35dfa5ec423276462e25c86"
	}
}
```

## getblocktemplate

For miners: the next block, everything is in it but the work. The reward goes to `wallet_address`.

```
{
	"jsonrpc": "2.0",
	"id": "test",
	"method": "getblocktemplate",
	"params": {
		"reserve_size": 8,
		"wallet_address": "Ladpu63NXAQPuTzFNPRcSqS8CVsLM8T2w11uMjwPCXmkGc9bnHv6pY5hmreainiR9gKUQ8pHXFh6ASUHj8bfjmrwS1Wq1Lv"
	}
}
```

```
{
	"id": "test",
	"jsonrpc": "2.0",
	"result": {
		"blocktemplate_blob": "0400f6a19e5de1817069acaacf013795f6c25ccea3e9730c27d961e8fcd9f43b945a0100...",
		"difficulty": 95429,
		"height": 14372542,
		"reserved_offset": 203,
		"status": "OK"
	}
}
```

| Field | |
|---|---|
| `blocktemplate_blob` | the block in hexadecimal |
| `reserved_offset` | where the free place begins, `reserve_size` bytes of it, 255 at most. A pool writes there something different for each of its miners |
| `difficulty`, `height` | how much work is wanted, and the number of the block |

A node that has no neighbours or has not caught up with them refuses with the code -9: nobody would take the block. Ask again later.

## submitblock

For miners: a block that has been found. `status` is `OK` if it has got into the chain.

```
{
	"jsonrpc": "2.0",
	"id": "test",
	"method": "submitblock",
	"params": ["0400f6a19e5d..."]
}
```
