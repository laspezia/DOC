# The node by HTTP

[По-русски](api-http-RU.md)

`sldd` answers programs on port 33712 of the same computer. The settings are in `sldd.conf`: `rpc-bind-port`, `rpc-bind-ip`, `rpc-user` and `rpc-password`
(HTTP Basic). There are two kinds of questions: the ones below have an address of their own each, the others go to `/json_rpc` and are in
[api-json-EN.md](api-json-EN.md). The examples are answers of a real node of build 787.

A question is sent by `POST`, its body is JSON. If there is nothing to say, send `{}`.

    curl http://127.0.0.1:33712/getheight -d "{}"

- Sums are whole numbers of the smallest units, 1 SLD is 1 000 000 of them.
- `status` of a good answer is `OK`, otherwise it tells what is wrong.
- 404 - there is no such address. 500 with the text `Core is busy` - the node has not caught up with the network yet. Only `/getinfo`, `/getheight` and
  `/stop_daemon` are answered at that time.
- A node with `public = true` refuses `/start_mining`, `/stop_mining` and `/stop_daemon`.

## /getinfo

The state of the node.

```
{
	"alt_blocks_count": 0,
	"difficulty": 95429,
	"full_deposit_amount": 0,
	"full_deposit_interest": 0,
	"grey_peerlist_size": 7,
	"height": 14372542,
	"incoming_connections_count": 0,
	"last_known_block_index": 14372541,
	"outgoing_connections_count": 2,
	"status": "OK",
	"tx_count": 248486,
	"tx_pool_size": 0,
	"white_peerlist_size": 2
}
```

| Field | |
|---|---|
| `height` | how many blocks the node has. The first one has the number 0, so the last one is `height` - 1 |
| `last_known_block_index` | the number of the last block of the network, as the neighbours say. The node has caught up if it is `height` - 1 |
| `difficulty` | of the next block: so many hashes it takes on average |
| `tx_count` | payments in the chain, the ones to miners are not counted |
| `tx_pool_size` | payments that wait for a block |
| `alt_blocks_count` | blocks of other branches the node remembers |
| `outgoing_connections_count`, `incoming_connections_count` | neighbours |
| `white_peerlist_size`, `grey_peerlist_size` | nodes we have talked to, and those we have only heard of |
| `full_deposit_amount`, `full_deposit_interest` | always 0, this coin has no deposits |

## /getheight

How many blocks the node has.

```
{
	"height": 14372542,
	"status": "OK"
}
```

## /gettransactions

Payments by their hashes, as they lie in the blocks, in hexadecimal. Those that are not in the chain are in `missed_tx`.

```
{
	"txs_hashes": [
		"387c60428f4b62c800ad111bac6e4e72ef4e27e712fee7f3c50447d415c81c4b",
		"08ad0c5de471132bb1f1c4c09e1884ec594458f41d8db78c0c4450b9d3eeadc8"
	]
}
```

```
{
	"missed_tx": ["08ad0c5de471132bb1f1c4c09e1884ec594458f41d8db78c0c4450b9d3eeadc8"],
	"status": "OK",
	"txs_as_hex": ["01b1ab0201ff9fab02018084af5f028fad9916aa6b99433f97a5dec1aad308ef96f4778347c68aed4716dbbd136ed9210122369e991fac37ef5b8efaae4e3e689b8d2316b09ccc880a5a17863b12cce82f"]
}
```

The same in a readable form is `transaction_json` of [api-json-EN.md](api-json-EN.md).

## /sendrawtransaction

Gives a payment to the network. It has to be made and signed already, a wallet does that.

```
{
	"tx_as_hex": "01d6b80101ff..."
}
```

`status` is `OK` if the node has taken the payment and passed it on. `Failed` - the payment is wrong, `Not relayed` - it is right, but it is not passed on, for
example because the node has it already.

## /start_mining

Mines to this address with so many threads. While the node has no neighbours, the work waits for them.

```
{
	"miner_address": "Ladpu63NXAQPuTzFNPRcSqS8CVsLM8T2w11uMjwPCXmkGc9bnHv6pY5hmreainiR9gKUQ8pHXFh6ASUHj8bfjmrwS1Wq1Lv",
	"threads_count": 2
}
```

`status`: `OK`, `Failed, wrong address` or `Failed, mining not started` - for example, it goes on already.

## /stop_mining

Stops it.

## /stop_daemon

Saves everything and stops the node.

## The questions of wallets

`/getblocks.bin`, `/queryblocks.bin`, `/queryblockslite.bin`, `/get_o_indexes.bin`, `/getrandom_outs.bin`, `/get_pool_changes.bin` and
`/get_pool_changes_lite.bin` are for `sldw`. They are not in JSON but in the binary form nodes talk in to each other, and they change together with the
wallet. Their fields are in `src/Rpc/CoreRpcServerCommandsDefinitions.h`.
