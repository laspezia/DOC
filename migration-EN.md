# The plan of migration to the new daemon

[По-русски](migration-RU.md)

On every node the new daemon is put next to the old one: in a folder of its own, with its own copy of the chain and its own ports. The old one goes on working as before.
When it is clear that the new ones are all right, the old ones are turned off.

**The old daemons have to be turned off before block 14 500 000, that is about the 29th of January 2027.**

## 1. Put the new daemon in

It needs about 20 GB of disk and 400 MB of memory.

1. Take a fresh build, 794 or newer: https://github.com/laspezia/sld/releases. Unpack it into a new folder, `D:\Soldo-new` for example.
2. Stop the old daemon with `exit`.
3. Copy `chain.data` from the folder of the old chain into `D:\Soldo-new\chain`. By default the old chain is in `%APPDATA%\sld`, on Linux in `~/.sld`. The other files are not
   needed.
4. Start the old daemon again.
5. Make a file `sldd.conf` in `D:\Soldo-new`:

       data-dir = D:\Soldo-new\chain
       p2p-bind-port = 33721
       rpc-bind-port = 33722
       add-priority-node = 127.0.0.1:33711

6. Start `sldd` from `D:\Soldo-new`.

The first start makes an index of the chain for about 20 minutes. It may be interrupted and goes on next time. Then the daemon catches up with the network and connects to the others,
old and new.

Port 33721 has to be open in the firewall, and on the router too if it does not open ports by itself. In the Windows firewall the daemon opens it itself since build 796, if it is started once as administrator. Take the same ports on all the nodes: they tell the new daemons from the old
ones.

For a Windows service and not a program, instead of step 6, in a console opened as administrator: `slddsvc install`. All the settings are in [settings-sldd-EN.md](settings-sldd-EN.md).

## 2. See that the nodes know each other

In the console of the new daemon:

| Command | What to look at |
|---|---|
| `stat` | the height is about the same as the old daemon has |
| `block 14370000` | the first line, `block_id`, is the same on all the nodes, old and new. Take any height that is not long ago |
| `connects` | there are connections with other nodes |
| `peers` | addresses with port 33721 are new daemons, with port 33711 old ones |

There are more new daemons in `peers` with every node. One whose port is closed from outside does not get into this list, though it works.

## 3. Check wallets and payments

1. Copy the file of the wallet. The new program changes its format, the old one will not open it after that.
2. Open the copy with the new wallet through the new daemon:

       sldw --daemon-port 33722 --wallet-file copy.wallet

3. Compare the balance. **1 old SLD is shown as 100 SLD by the new programs**: it is the same money, written another way.
4. Send a small payment from the new wallet to an old one and back, wait for the confirmations.
5. Start the new daemon again and see that it goes on from the same place.

While this is going on, do not pay from the old file and from its copy at the same time.

## 4. Collect the statistics

For each node, once in a few days:

| Node | Build | Height | `block_id` is the same | Connections | New ones in `peers` | Payments went through | Remarks |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

If something is wrong, stop the new daemon and send its log: `sldd.log` next to the program, or `slddsvc.log` in the folder of the chain if it is a service. The old daemon and its chain have not been touched.

## 5. Turn the old daemons off

When there is a new daemon on every node, `block_id` is the same everywhere and payments go through:

1. Move the wallets, the miners and your own programs to the new daemon.
2. Stop the old daemon and take it out of what starts by itself.
3. Give the usual ports back to the new one. Remove three lines from its `sldd.conf`: `p2p-bind-port`, `rpc-bind-port` and `add-priority-node`. Start it again.
4. See that there are connections in `connects`. The wallet does not need `--daemon-port` any more.

The usual ports are needed because a newcomer looks for the network at them.

## 6. Erase the old chains

In a couple of months, when it is certain that nobody goes back to the old programs, the folder of the old chain can be deleted. Make sure first that there are no wallet files in it.
