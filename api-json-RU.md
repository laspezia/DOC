# Узел по JSON-RPC

[In English](api-json-EN.md)

`POST` на `http://127.0.0.1:33712/json_rpc`, JSON-RPC 2.0. О порте, пароле и вопросах, у которых есть свои адреса, — в
[api-http-RU.md](api-http-RU.md). Примеры — ответы настоящего узла сборки 787.

    curl http://127.0.0.1:33712/json_rpc -d '{"jsonrpc":"2.0","id":"test","method":"getblockcount","params":{}}'

- Суммы — целые числа мельчайших единиц, в 1 SLD их 1 000 000.
- Блоки считаются с 0.
- `id` возвращается таким, каким пришёл.

Если что-то не так, вместо `result` приходит `error`:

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

| Код | |
|---|---|
| -32700 | это не JSON |
| -32600 | нет `method` |
| -32601 | такого метода нет |
| -32602 | неверные параметры |
| -32603 | у узла не получилось, как именно — в `message` |
| -1 | параметр неверен, или такого платежа нет |
| -2 | блока с таким номером ещё нет |
| -3 | `reserve_size` больше 255 |
| -4 | неверный адрес |
| -5 | узел не смог этого сделать: например, блока с таким хешем нет |
| -6 | это не блок |
| -7 | блок не принят: он негоден или опоздал |
| -9 | узел не догнал сеть, или у него нет соседей. Пока он догоняет, отвечает только на `getblockcount`, `getcurrencyid` и `get_blockchain_settings` |

## getblockcount

Сколько у узла блоков. Номер последнего — `count` - 1.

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

Хеш блока по его номеру.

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

Последний блок, без платежей.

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

| Поле | |
|---|---|
| `height`, `depth` | номер блока и сколько блоков стоит на нём |
| `hash`, `prev_hash` | хеш этого блока и предыдущего |
| `major_version`, `minor_version` | версия правил: с блока 14 500 000 — 5, до него — 4 |
| `timestamp` | когда сделан, в секундах с 1970 года, по часам майнера |
| `difficulty` | столько хешей на него уходило в среднем |
| `nonce` | число, которое искал майнер |
| `reward` | сколько получил майнер, вместе с комиссиями |
| `orphan_status` | `true` — блок из другой ветки, а не из цепочки |

## getblockheaderbyhash

То же о блоке с таким хешем. Вид ответа тот же.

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

То же о блоке с таким номером.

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

Этот блок и 30 перед ним, от нового к старым.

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

| Поле | |
|---|---|
| `cumul_size` | сколько байтов занимает блок со всеми платежами |
| `tx_count` | сколько в нём платежей, считая награду |

## block_json

Всё о блоке. Кроме полей из `getlastblockheader`, в ответе есть

| Поле | |
|---|---|
| `transactions` | платежи, первый — награда майнеру: `hash`, `amount_out` — сколько отдаёт, `fee` — комиссия, `size` — байты |
| `baseReward`, `totalFeeAmount` | сама награда и комиссии всех платежей |
| `blockSize`, `transactionsCumulativeSize` | размер всего блока и его платежей, байты |
| `sizeMedian`, `effectiveSizeMedian`, `penalty` | обычный размер последних блоков, размер, до которого за толщину не штрафуют, и какая часть награды снята штрафом |
| `alreadyGeneratedCoins`, `alreadyGeneratedTransactions` | сколько монет выпущено вместе с этим блоком и сколько было платежей, считая награды |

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

Всё о платеже, который есть в цепочке. Те, что ещё ждут блока, — в `transactions_pool_json`.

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

| Поле | |
|---|---|
| `block` | блок, в котором он лежит |
| `tx.vin` | что тратится. Вид `02`: `key_offsets` — номера монет этой суммы, среди которых прячется настоящая, каждый отсчитан от предыдущего; `k_image` не даёт потратить её снова. Вид `ff`: новые монеты, награда |
| `tx.vout` | что создаётся: сумма и одноразовый ключ. Чьи они, знает только получатель |
| `tx.unlock_time` | раньше этого блока (число маленькое) или этого времени (большое) монеты не потратить |
| `tx.""` | подписи, у поля нет имени |
| `txDetails.mixin` | среди скольких монет прячется настоящая, у награды 0 |
| `txDetails.paymentId` | идентификатор платежа, если он есть |

## transactions_pool_json

Платежи, которые ждут блока.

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

Числа монеты. Поля, где пусто или 0, здесь ничего не значат и оставлены для программ, которые их ждут.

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

| Поле | |
|---|---|
| `DIFFICULTY_TARGET`, `EXPECTED_NUMBER_OF_BLOCKS_PER_DAY` | секунд между блоками и сколько это блоков в сутки: до блока 14 500 000 — 20 и 4320, с него — 120 и 720 |
| `CRYPTONOTE_MINED_MONEY_UNLOCK_WINDOW` | через сколько блоков можно потратить награду: до перехода 18, после 12 |
| `CRYPTONOTE_DISPLAY_DECIMAL_POINT` | знаков после точки |
| `MINIMUM_FEE`, `DEFAULT_DUST_THRESHOLD` | наименьшая комиссия и сдача, которая так мала, что уходит майнеру |

## getcurrencyid

Хеш самого первого блока: узел ли это Soldo.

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

Для майнеров: следующий блок, в котором есть всё, кроме работы. Награда пойдёт на `wallet_address`.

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

| Поле | |
|---|---|
| `blocktemplate_blob` | блок шестнадцатеричными цифрами |
| `reserved_offset` | где начинается свободное место: `reserve_size` байтов, не больше 255. Пул пишет туда каждому своему майнеру разное |
| `difficulty`, `height` | сколько работы нужно и номер блока |

Узел, у которого нет соседей или который их ещё не догнал, отказывает с кодом -9: такой блок никто не взял бы. Спросите позже.

## submitblock

Для майнеров: найденный блок. `status` — `OK`, если он вошёл в цепочку.

```
{
	"jsonrpc": "2.0",
	"id": "test",
	"method": "submitblock",
	"params": ["0400f6a19e5d..."]
}
```
