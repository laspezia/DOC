# sldd.conf: the settings of the node

[По-русски](settings-sldd-RU.md)

The ports, the folder of the chain, the neighbours and everything else the node `sldd` and the service `slddsvc` can be told. For builds 787 to 796.

## The file

At the first start `sldd` puts `sldd.conf` next to itself. Every setting is there, commented out, so the file changes nothing until you remove a `#`.
Save it and start the node again: it is read only at the start.

    # a comment
    rpc-bind-port = 33722
    data-dir = D:\Soldo\second
    no-upnp = true

- A line is `name = value`. Everything after `#` is a comment, **in the middle of a line too**: a path or a password with `#` in it cannot be written here.
- No quotation marks around a path with spaces.
- A switch is `name = true` or `name = false`.
- `add-peer`, `add-priority-node`, `add-exclusive-node` and `seed-node` are lists: a line for each node, two nodes in one line are an error. What is in the file and in the command line adds up.
- A name that does not exist or a value that does not fit stops the node, it says which line is wrong.

The same names work in the command line with two dashes in front, `sldd --rpc-bind-port 33722`, and there they are stronger than in the file.
Three of them are only for the command line: `--config-file`, `--rollback`, `--version`.

Which file is taken:

1. the one named by `--config-file D:\Soldo\second.conf`. If there is no such file, the node makes one with all the settings commented out and does not start: write
   what you need there and start it again;
2. `sldd.conf` in the folder of the program;
3. `sld.ini` in the data directory, as in old programs.

The log says which one it was: `Settings: D:\Soldo\sldd.conf`.

## Several nodes on one computer

Each needs three things of its own:

| Setting | The first node | The second node |
|---|---|---|
| `data-dir` | `D:\Soldo\one` | `D:\Soldo\two` |
| `p2p-bind-port` | `33711` | `33721` |
| `rpc-bind-port` | `33712` | `33722` |

**A folder for each node** is the simplest way: its own copy of `sldd.exe` and its own `sldd.conf` next to it. The log is there too. The second one as a whole:

    data-dir = D:\Soldo\two
    p2p-bind-port = 33721
    rpc-bind-port = 33722
    # take the chain from the first node, it is quicker than from the network
    add-priority-node = 127.0.0.1:33711

**Or one program and a file for each node:**

    sldd --config-file D:\Soldo\one.conf
    sldd --config-file D:\Soldo\two.conf

A third node, a fourth and so on are made in the same way, with other ports and another folder.

**The chain** need not be downloaded again. Stop the first node, copy its whole data directory, start both. Do not copy the folder of a working node.

**The wallet and the miner** look for the node at port 33712. To send them to another one:

    sldw --daemon-port 33722 --wallet-file my.wallet
    sldm --daemon-rpc-port 33722 ...

**The router.** By default a node asks the router to open its port. Different ports do not disturb each other. If you open them by hand, open each one; if the port outside
is another one, name it in `p2p-external-port`.

**As Windows services** several nodes work too. The name of the service is one more setting that has to be different, write it into the settings of the second node:

    service-name = slddsvc2

Then everything is as with one node: `slddsvc install` in the folder of the second node, and there `slddsvc status`, `stop`, `start`, `uninstall`. If the settings are not
in `sldd.conf` next to the program, name the file in each of these commands: `slddsvc status --config-file D:\Soldo\two.conf`. In the list of services the nodes are
`Soldo node` and `Soldo node (slddsvc2)`. Take the service out before you change its name in the settings.

`sldd` does not look at this setting.

If something is not separate, the node does not start and says why:

| What it says | What it is |
|---|---|
| `another daemon already works with this chain` | two nodes have the same `data-dir` |
| `Cannot listen to other nodes at port 33711` | the port is taken: another node has the same `p2p-bind-port`, or another program has it |
| `Cannot serve programs at port 33712` | the same with `rpc-bind-port` |
| `the service "slddsvc" is installed already` | two nodes have the same `service-name`. The first one goes on working, the second one is not installed |
| `the service "slddsvc" belongs to another program` | the same: `slddsvc` from one folder does not start, stop or take out the service of another one |

## All the settings

### The folder and the files

| Name | By default | What it is |
|---|---|---|
| `data-dir` | `%APPDATA%\sld`, in Linux `~/.sld` | where the chain is. Write the full path: a short one is counted from the folder the program was started in |
| `checkpoints` | `checkpoints.txt` next to the program | checkpoints that came after this program. If a file is named here and is not there, the node does not start |
| `log-file` | the name of the program with `.log`, next to it; with `--config-file` - the name of that file with `.log`, next to it. For the service - `slddsvc.log` in the data directory | a name without a folder is put next to the program |
| `log-level` | `2` | 0 - errors only, 1 - warnings, 2 - what is going on, 3 - details, 4 - everything |
| `no-console` | `false` | no commands from the keyboard, to start it from a script |
| `service-name` | `slddsvc` | the name of the Windows service, only for `slddsvc`. Up to 64 latin letters, digits, `-` and `_` |

### The network of nodes

| Name | By default | What it is |
|---|---|---|
| `p2p-bind-port` | `33711` | the port for other nodes |
| `p2p-bind-ip` | all addresses, IPv4 and IPv6 | the address to listen at |
| `p2p-external-port` | the same as `p2p-bind-port` | the port others see, if the router has another one open |
| `no-upnp` | `false` | do not ask the router to open the port |
| `no-firewall-rule` | `false` | do not open the port in the Windows firewall, nor the port for wallets if `rpc-bind-ip` lets other computers in. Since build 796 |
| `hide-my-port` | `false` | do not tell the others how to reach this node |
| `add-peer` | | a node to stay connected to. It goes into the list of known nodes at once, though it has not answered yet |
| `add-priority-node` | | the same, but it gets into the list of known nodes only when it has answered |
| `add-exclusive-node` | | connect only to these nodes, `add-peer`, `add-priority-node`, `seed-node` and the list of known nodes are not used then. Those who connect to this node themselves are let in all the same |
| `seed-node` | those in the program | whom a new node asks about the others |
| `allow-local-ip` | `false` | take addresses of home networks from any node. Without it only a node of the same network is believed |

A node is written as `node.example:33711`, `192.0.2.1:33711`, or `[2001:db8::1]:33711` for IPv6. The port is always needed.

### Wallets and programs

| Name | By default | What it is |
|---|---|---|
| `rpc-bind-port` | `33712` | the port for wallets, miners and other programs |
| `rpc-bind-ip` | `127.0.0.1` | only the programs of this computer. With another address others can reach it, set `public` then |
| `public` | `false` | a node for other people's wallets: the commands that change something are refused |
| `rpc-user`, `rpc-password` | | ask for a name and a password. `sldw` sends them if they are in `--daemon-address name:password@host:port` |
| `rpc-allow-origin` | none; `*` with `public` | the site whose pages may ask this node from a browser |

What can be asked is in [api-http-EN.md](api-http-EN.md) and [api-json-EN.md](api-json-EN.md).

### Mining and the processor

| Name | By default | What it is |
|---|---|---|
| `start-mining` | | mine to this address from the start |
| `mining-threads` | `1` | how many threads |
| `below-minimum` | `false` | mine without other nodes too and never throw away the last blocks. For the one who starts a network or keeps its last node |
| `check-threads` | `0` - a half of the processor | threads to check new blocks with while the node is catching up |
| `extra-messages-file` | | a file with texts for the blocks you mine, a line for each, in base64 |

### To try things

| Name | By default | What it is |
|---|---|---|
| `testnet` | `false` | a network of its own for tests. It needs its own `data-dir`; the wallet and the other nodes need `--testnet` too |
