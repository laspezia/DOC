# Узел по HTTP

[In English](api-http-EN.md)

`sldd` отвечает программам на порту 33712 этого же компьютера. Настройки — в `sldd.conf`: `rpc-bind-port`, `rpc-bind-ip`, `rpc-user` и `rpc-password`
(HTTP Basic). Вопросы бывают двух видов: у тех, что ниже, у каждого свой адрес, остальные идут на `/json_rpc` и описаны в
[api-json-RU.md](api-json-RU.md). Примеры — ответы настоящего узла сборки 787.

Вопрос отправляется методом `POST`, тело — JSON. Если сказать нечего, пошлите `{}`.

    curl http://127.0.0.1:33712/getheight -d "{}"

- Суммы — целые числа мельчайших единиц, в 1 SLD их 1 000 000.
- `status` хорошего ответа — `OK`, иначе там сказано, что не так.
- 404 — такого адреса нет. 500 с текстом `Core is busy` — узел ещё не догнал сеть. В это время он отвечает только на `/getinfo`, `/getheight` и
  `/stop_daemon`.
- Узел с `public = true` отказывает в `/start_mining`, `/stop_mining` и `/stop_daemon`.

## /getinfo

Состояние узла.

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

| Поле | |
|---|---|
| `height` | сколько у узла блоков. У первого номер 0, поэтому номер последнего — `height` - 1 |
| `last_known_block_index` | номер последнего блока сети, по словам соседей. Узел догнал сеть, если это `height` - 1 |
| `difficulty` | сложность следующего блока: столько хешей на него уходит в среднем |
| `tx_count` | платежи в цепочке, награды майнерам не считаются |
| `tx_pool_size` | платежи, которые ждут блока |
| `alt_blocks_count` | блоки других веток, о которых узел помнит |
| `outgoing_connections_count`, `incoming_connections_count` | соседи: к кому пришли мы и кто пришёл к нам |
| `white_peerlist_size`, `grey_peerlist_size` | узлы, с которыми мы говорили, и те, о которых только слышали |
| `full_deposit_amount`, `full_deposit_interest` | всегда 0, вкладов у этой монеты нет |

## /getheight

Сколько у узла блоков.

```
{
	"height": 14372542,
	"status": "OK"
}
```

## /gettransactions

Платежи по их хешам, в том виде, в каком они лежат в блоках, шестнадцатеричными цифрами. Те, которых в цепочке нет, попадают в `missed_tx`.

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

То же в читаемом виде — `transaction_json` из [api-json-RU.md](api-json-RU.md).

## /sendrawtransaction

Отдаёт платёж в сеть. Он должен быть уже собран и подписан, это делает кошелёк.

```
{
	"tx_as_hex": "01d6b80101ff..."
}
```

`status` — `OK`, если узел взял платёж и передал дальше. `Failed` — платёж негоден, `Not relayed` — годен, но дальше не передан: например, он у узла уже есть.

## /start_mining

Добывать на этот адрес во столько-то потоков. Пока у узла нет соседей, работа их ждёт.

```
{
	"miner_address": "Ladpu63NXAQPuTzFNPRcSqS8CVsLM8T2w11uMjwPCXmkGc9bnHv6pY5hmreainiR9gKUQ8pHXFh6ASUHj8bfjmrwS1Wq1Lv",
	"threads_count": 2
}
```

`status`: `OK`, `Failed, wrong address` — адрес неверен, или `Failed, mining not started` — не началось: например, добыча уже идёт.

## /stop_mining

Прекращает добычу.

## /stop_daemon

Сохраняет всё и останавливает узел.

## Вопросы кошельков

`/getblocks.bin`, `/queryblocks.bin`, `/queryblockslite.bin`, `/get_o_indexes.bin`, `/getrandom_outs.bin`, `/get_pool_changes.bin` и
`/get_pool_changes_lite.bin` нужны `sldw`. Они идут не в JSON, а в том двоичном виде, в котором узлы говорят друг с другом, и меняются вместе с
кошельком. Их поля перечислены в `src/Rpc/CoreRpcServerCommandsDefinitions.h`.
