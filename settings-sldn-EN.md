# The settings of sldn, the node in Delphi

This is about [`sldn`](https://github.com/laspezia/sldn). The main node, `sldd`, has a file of its own, `sldd.conf`.

[По-русски](settings-sldn-RU.md)

## Starting

    sldn

This is enough: the node opens its chain, connects to the others and tells what is going on. Commands can be typed in the same window: `stat` for what the node is busy with, the chain, the network and mining; `connects` for the neighbours; the number of a block; `help` for the list of all; `exit` to stop the node. Ctrl+C and closing the
window stop it properly too. Everything the node says goes to the journal as well.

| Colour | In the journal | What it is |
|---|---|---|
| light blue | `step` | a step, a new stage has begun: the start, the search for neighbours, catching up |
| green | `ok` | it has come off: the chain is open, the port is listened on, the node has caught up |
| red | `ERROR` | it has not |
| violet | `ok` | this node has found a block itself |
| blue | `branch` | blocks of another branch and going over to it |
| yellow | `WARN` | it works all the same, but it is worth a look |
| usual | | everyday business: a new neighbour, a new block |
| grey | | a detail that need not be read |

Before the text there is the topic: `node`, `chain`, `net`, `sync`, `peer`, `block`, `wallet`, `mine`. Each has a colour of its own.

If something is missing, the node says what and stays to wait for commands; `net` tries to start it again. The only thing that can be missing at first is the folder, `[node] folder`.

| | |
|---|---|
| `sldn` | the node with commands |
| `sldn run` | the node without commands, until Ctrl+C: for the task scheduler and other programs |
| `sldn service install` | the node as a Windows service |
| `sldn offline` | only commands, without the network: to look at the chain |

## Where the file is

By default it is `INI\sldn.ini` next to the program. Another file is named in the command line, together with any command:

    sldn --config-file D:\Soldo\node2.ini run

If there is no such file, the program makes it: all the settings are there with explanations, and all of them are switched off by a `;` at the beginning of the line. Remove the `;`, write your value and start the node again:
the file is read once, at the start. The program never changes a file that exists.

If there is an `sldd.conf` next to the program, the new file gets its values at once, see [below](#a-file-made-from-slddconf).

At the start the node says which file it has read. If there is a name it does not know, it says so too: `There is no such setting: [net] lisen`. Look at these lines after every change.

## How it is written

    ; a remark
    [net]
    listen = 33711

- a name in square brackets begins a section, and the settings of the section follow it. The same name in different sections means different things: `listen` in `[net]` is for nodes, in `[rpc]` for wallets;
- spaces around `=` do not matter, nor do capital letters in names;
- a path with spaces may be written as it is or in quotes;
- letters that are not Latin are read both in UTF-8 and in the encoding of Windows;
- if a name is written twice in a section, the first one counts.

## A file made from sldd.conf

Where `sldd` has worked already, nothing has to be written twice. Put `sldn.exe` next to `sldd.conf` and start it: the new `sldn.ini` is filled in. For a file named with `--config-file` the program looks for `sldd.conf` next to that
file, not next to itself. At the first start the node says where the values have come from and what it has not taken.

| `sldd.conf` | `sldn.ini` |
|---|---|
| `data-dir` | `[node] folder`: the folder `sldn` inside that one. If the chain of `sldd` is there already, `[chain] folder` too: the node takes the blocks from it |
| `p2p-bind-ip`, `p2p-bind-port` | `[net] listen`; `33711` if no port is named |
| `add-peer`, `add-priority-node` | `[net] friends` |
| `add-exclusive-node` | `[net] only` |
| `seed-node` | `[net] seeds` |
| `p2p-external-port`, `hide-my-port`, `no-firewall-rule`, `testnet` | `[net] outside`, `hide`, `nofirewall`, `testnet` |
| `rpc-bind-ip`, `rpc-bind-port` | `[rpc] listen`; `33712` if no port is named |
| `rpc-user`, `rpc-password`, `public` | `[rpc] user`, `password`, `public` |
| `rpc-allow-origin` | `[rpc] origin`; `*` if no site is named and the node is public, as `sldd` itself does |
| `start-mining`, `mining-threads` | `[mine] address`, `threads` |

`sldn` has nothing for the rest. `service-name` is left out on purpose: `slddsvc` may already be installed under that name. If there is no `data-dir`, write the folder into `[node]` yourself.

The ports are the same, so the two nodes cannot work at once: stop `sldd` or give `sldn` other ports. `sldd.conf` is read once, while there is no `sldn.ini`. To have the file filled in again, delete `sldn.ini` and start the program.

## All the settings

| Section | Name | If nothing is said | What it is |
|---|---|---|---|
| `[node]` | `folder` | the node does not start | where this node keeps its chain |
| `[chain]` | `folder` | the blocks come over the network | the folder of `sldd`, to take the blocks from |
| `[net]` | `listen` | nobody can come to the node | the port for other nodes |
| `[net]` | `friends` | nobody | nodes to connect to at once |
| `[net]` | `only` | no limits | call these nodes and nobody else |
| `[net]` | `seeds` | the ones the program knows | nodes to ask about the others |
| `[net]` | `outside` | the port in `listen` | the port that is open on the router |
| `[net]` | `hide` | the others are told | `1`: do not tell how to reach this node |
| `[net]` | `nofirewall` | the node opens its port itself | `1`: leave the Windows firewall alone |
| `[net]` | `testnet` | the real network | `1`: the test network |
| `[rpc]` | `listen` | wallets are not answered | the port for wallets |
| `[rpc]` | `user`, `password` | nobody is asked | ask wallets for a name and a password |
| `[rpc]` | `origin` | no sites | the site whose pages may ask the node |
| `[rpc]` | `public` | the node is yours only | `1`: the node is open to other people's wallets |
| `[mine]` | `address` | the node does not mine | mine for this address |
| `[mine]` | `threads` | `1` | how many threads mine |
| `[service]` | `name` | `sldn` | the name of the Windows service |
| `[log]` | `days` | `30` | how many days the journal is kept |

### [node] folder

A folder of this node, empty at first. The node puts into it `blocks.data` (the blocks), `node.db` (the database that finds things in them), `peers.txt` (the nodes it knows), `pool.data` (payments that wait for a block) and the folder `log`.
One may put `checkpoints.txt` there.

The whole chain takes 17.4 GB and grows; with the blocks of `sldd` (see below) the node has 3 GB of its own.

If this is the folder of `sldd` itself, the one with `chain.data`, the node understands it so: it takes the blocks from there and keeps its own things inside, in the folder `sldn`.

**Two nodes cannot share a folder.** The second one stops at once: `Another node is running with the folder D:\Soldo\node1`. The first one does not suffer.

### [chain] folder

The folder of `sldd`, the one with `chain.data`; any build will do. The first thing a new node does is to take the blocks from that file, not from the network:

    [node]
    folder = D:\Soldo\node1
    [chain]
    folder = D:\Soldo\sldd

It is done once and takes about half an hour. The node can be stopped at any moment, the next start goes on. `sldd` may work meanwhile: its file is only read. Every block is checked in the same way as one that has come over the network.

The blocks are not copied, the node remembers where they lie in that file. So the folder must stay where it is as long as the node lives, and the chain of `sldd` must not be deleted. Several nodes may use one such folder, and it saves a lot of disk: the
chain is there once, and every node adds about 3 GB of its own.

`sldn adopt` does the same without the network.

### [net] listen

The port where the node waits for other nodes. The usual one for Soldo is 33711, any free one will do.

    listen = 33711
    listen = 127.0.0.1:33711
    listen = 127.0.0.1:33711, [::1]:33711

A number alone means this port at every address of the computer. With an address the node waits only there: at 127.0.0.1 only programs of the same computer can come. In the test network a number alone means the port at 127.0.0.1.

The node opens a port that other computers come to in the Windows firewall itself, before it begins to listen: `Port 33711 is open for this program in the Windows firewall now`. This needs the rights of an administrator: start the node with them
once, or install it as a service. Where Windows gives the rights without asking, it manages without that. A rule that forbids something to the program is left alone, the node only names it. The port for wallets is opened in the same way if
`[rpc] listen` lets other computers in and there is no rule for this port yet. `nofirewall = 1` switches all this off.

If the port is taken, the node stops and names it: `Cannot listen on 127.0.0.1:33711`.

### [net] friends, [net] only

Addresses or names with ports, divided by commas:

    friends = 127.0.0.1:33721, node.example:33711

The address behind a name is asked for again every ten minutes, so a node whose address changes is found again by itself.

With `friends` the node calls these addresses at once and gets acquainted with others through them. With `only` it calls these nodes and nobody else, but others may still come to it by themselves; to
let nobody in, leave `[net] listen` out. A node without both begins with the seed nodes.

### [net] seeds, outside, hide

- `seeds`: nodes that are called only when there is nobody else to call. A new node learns about the others from them. The program knows several itself, here one can add more, by address or by name;
- `outside`: other nodes are told to call the port from `listen`. If the router lets them in by another port, write it here. `sldn` does not ask the router to open a port, it has to be done by hand;
- `hide = 1`: others are not told how to reach this node. It works as before, but nobody comes to it.

### [net] testnet

`1` turns the test network on: it has a chain of its own, which begins from nothing, and the rules of the fork come early in it. The coins in it are worth nothing. It is for trying things out. The folder in `[node]` must be another one:
the node does not mix the chains and stops if the folder is of the other network.

### [rpc] listen

The port for wallets and other programs that ask the node by HTTP. The usual one is 33712. It is written the same way as `[net] listen`, but a number alone always means 127.0.0.1 here: the wallets of this computer only. To let others in, name an address, `0.0.0.0:33712`. It must be another port than the one for nodes. A wallet is told about it in its command line:

    sldw --daemon-address 127.0.0.1:33712 --wallet-file mywallet.wallet

### [rpc] user, password

The node answers only those who send this name and password. For wallets: `--daemon-address name:password@127.0.0.1:33712`.

The password is written in the file as it is. Everybody who can read the file can see it, so do not take a password you use anywhere else.

### [rpc] origin

Browsers send requests on behalf of the pages they show, and any page could ask your node. Such requests are refused. Here one names the site that may do it, as `https://explorer.example`. `*` lets in any site, and that is dangerous for a node
of your own.

### [rpc] public

`1` is for a node that serves other people's wallets. They can see the chain and send payments, but can neither mine with the node nor stop it.

### [mine] address, threads

If there is an address, the node mines for it from the very start. A node without neighbours in the real network does not mine, it waits. The same can be done by hand: `mine <address> 2` and `mine off`.

### [service] name

The name under which `sldn service install` puts the node into the services of Windows. If there is one such node on the computer, nothing has to be written here. If there are several, each needs a name of its own.

### [log] days

The journal is in the folder of the node, `log\YEAR-MONTH-DAY.txt`, a file for each day. Files older than this are deleted. `0`: never.

## Asking a node that is running

A node that works as a service has no window. Start the program once more with the same settings and a command, and it asks the running node:

    sldn --config-file D:\Soldo\node1.ini status
    sldn --config-file D:\Soldo\node1.ini peers
    sldn --config-file D:\Soldo\node1.ini mine off

These are `stat`, `connects`, `info`, `peers`, `pool`, `block`, `last`, `list`, `tx`, `find`, `coin`, `mine`, `rollback` and `checkpoints`. The question goes through the port for wallets, so `[rpc] listen` must be set; the name and the password are taken from
the same file. A node with `public = 1` does not take commands. If no node is running, the program opens the chain and answers itself.

`checkpoints write` puts a file `checkpoints.txt` with the hashes of old blocks into the folder of the node. Another node that gets this file will check the chain up to the last of them quickly and will not let itself be led onto another one. Take such a
file only from somebody you trust. The files of `sldd` and `sldn` are the same.

## Several nodes on one computer

One program is enough. Every node needs a file of its own with four things that nobody else has: the folder, the port for nodes, the port for wallets and, if it is going to be a service, the name.

| | first | second |
|---|---|---|
| file | `D:\Soldo\node1.ini` | `D:\Soldo\node2.ini` |
| `[node] folder` | `D:\Soldo\node1` | `D:\Soldo\node2` |
| `[net] listen` | `33711` | `33721` |
| `[rpc] listen` | `33712` | `33722` |
| `[service] name` | `sldn1` | `sldn2` |

`node1.ini`:

    [node]
    folder = D:\Soldo\node1
    [net]
    listen = 33711
    [rpc]
    listen = 33712
    [service]
    name = sldn1

`node2.ini` is the same with the numbers of the second column, and it knows the first node:

    [node]
    folder = D:\Soldo\node2
    [net]
    listen = 33721
    friends = 127.0.0.1:33711
    [rpc]
    listen = 33722
    [service]
    name = sldn2

Start each in a window of its own:

    sldn --config-file D:\Soldo\node1.ini run
    sldn --config-file D:\Soldo\node2.ini run

or, from a console opened as administrator, as services:

    sldn --config-file D:\Soldo\node1.ini service install
    sldn --config-file D:\Soldo\node2.ini service install

Afterwards every command needs the same file: `sldn --config-file D:\Soldo\node2.ini service status`. There are also `start`, `stop` and `remove`; the last one takes the service out and leaves the chain.

The second node takes the chain from the first one over the wire. It is quicker to stop the first node and to copy its folder.

An `sldd` can work beside them too, as long as the ports are different.

## If something is wrong

| The node says | What to do |
|---|---|
| `There was no such file, now there is` | the name of the file is wrong, or this is the first start. Open the file and fill it in |
| `Where may this node keep its chain` | write `[node] folder` |
| `The block ... is not where the base says` | the chain of `sldd` the node has taken its blocks from has been deleted, moved or begun anew. Put it back or write the new place into `[chain] folder`; if it is gone, empty the folder of the node, and it will begin from the start |
| `Another node is running with the folder` | give this node a folder of its own |
| `Cannot listen on 127.0.0.1:33711` | the port is taken by another node or program, take another one in `[net] listen` |
| `Cannot answer wallets on 127.0.0.1:33712` | the same for `[rpc] listen` |
| `Expected a port or an address with a port` | it is not a number from 1 to 65535 and not an address like `127.0.0.1:33711` |
| `Port ... is not open for this program in the Windows firewall` | start the node once as administrator, or allow it in the window that Windows shows |
| `The Windows firewall does not let others connect` | the rule it names forbids it. Delete the rule if this is not what you want |
| `The base in ... is of another network` | `testnet` has been changed, and the folder has not |
| `There is no such setting` | a misprint in a name or in a section |
| `... cannot be written, the node has to stop` | the disk is full or has failed. Nothing is spoiled: make room and start the node, it goes on from the last block it has saved. A service tries again every minute by itself |
| `The service ... belongs to another program` | this name is taken, write another one into `[service] name` |
| `It can be asked, if there is a port` | the node is running, but has no `[rpc] listen` |

The journal of a node is in its folder, `log\YEAR-MONTH-DAY.txt`.
