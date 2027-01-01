# How a Soldo node works

A document to read together with the code. Go from top to bottom: every section stands on the ones before it and names the unit where all of it is written. Open the unit:
its header says the same in more detail, and the code is below.

The code is `sldn`, a node of Soldo written in Delphi so that it can be read and understood. The rules of the network are the same as in `sldd`, the main node in C++, and so is everything said here about
blocks, payments and neighbours. `sldn` can read the chain, check everything in it, keep it, choose between branches, talk to other nodes, pass payments on, answer wallets and mine blocks.

[По-русски](how-the-node-works-RU.md)

## What a node is

A node is a program that keeps the whole history of the coin and trusts nobody. Soldo has no main server. Every node checks every block by itself, and they agree not because somebody has given an order but
because all of them count by the same rules and come to the same answer.

Hence the main law of all this code: **the answer must match the answers of the other nodes to the last bit.** An oddity in the rules is a rule too. To correct it "for the better" means to leave for a chain of
one's own. Rules can be changed only from a height announced beforehand; there is one, block 14 500 000.

To try everything below on real blocks, start `sldn` and type the number of a block. `sldn offline` is the same without the network: only to look at the chain that is there already.

## The order of reading

| No. | Unit | What it is about | What to look at in the program |
|---|---|---|---|
| 1 | `soldo.params` | the numbers of the coin and the history of the rules | - |
| 2 | `soldo.hash` | a hash, a tree of hashes | `info` |
| 3 | `soldo.bytes` | how numbers lie in bytes | - |
| 4 | `soldo.tx` | a payment: coins, rings, key images | `14365612`, then `tx 1` |
| 5 | `soldo.extra` | the "extra" of a payment | the same place, lines `its key`, `extra` |
| 6 | `soldo.block` | a block | `740622` |
| 7 | `soldo.root` | the outer block the work is done for | the line `version` |
| 8 | `soldo.money` | the lottery, the reward, the terms | the lines `reward`, `lottery`, `spendable` |
| 9 | `soldo.difficulty` | the difficulty | the line `difficulty` |
| 10 | `soldo.work` | the proof of work | the line `work` |
| 11 | `soldo.checkpoints` | checkpoints | `checkpoints` |
| 12 | `soldo.curve` | keys: points of a curve | - |
| 13 | `soldo.signature` | a ring signature and a key image | `rules 30000 rings=1` |
| 14 | `soldo.rules` | whether a payment and the form of a block are good | - |
| 15 | `soldo.coins` | the book of coins | `coin 1 12123237` |
| 16 | `soldo.tail` | the end of the chain: what to remember of the past | `status` |
| 17 | **`soldo.judge`** | **the court: the way of a block through the node** | `rules 30000` |
| 18 | `soldo.store` | the store: a file of blocks and a database | `status`, `find` |
| 19 | **`soldo.chain`** | **to take a block, to choose a branch, to go back** | `rollback 100` |
| 20 | `soldo.chainfile` | the chain of the C++ node on the disk | `info` |
| 21 | `soldo.adopt` | to take the blocks from an `sldd` on the same computer | `adopt` |
| 22 | `soldo.walk` | a run: we check ourselves by the old chain | `rules 30000` |
| 23 | `soldo.parcel` | a parcel: named values in bytes | - |
| 24 | `soldo.levin` | an envelope: where one parcel ends and another begins | - |
| 25 | `soldo.messages` | what nodes say to each other | - |
| 26 | `soldo.peers` | the address book | `peers` |
| 27 | `soldo.neighbour` | a neighbour and the wire to it | `peers` |
| 28 | **`soldo.sync`** | **to catch up with the others, to send out what is new** | `net` |
| 29 | **`soldo.node`** | **a node among others: meeting, neighbours, parting** | `net`, `status` |
| 30 | `sldn.net` | sockets and threads | `net` |
| 31 | **`soldo.pool`** | **the queue: payments that are not in blocks yet** | `pool` |
| 32 | `soldo.address` | an address: what one tells others to get money | - |
| 33 | **`soldo.template`** | **a template of the next block** | `mine` |
| 34 | `sldn.miner` | trying numbers | `mine`, `status` |
| 35 | `soldo.lone` | a node without neighbours | - |
| 36 | `soldo.rpc` | what a node answers a wallet | - |
| 37 | `sldn.http` | the door a wallet knocks at | - |
| 38 | `sldn.service` | a node without a window: a Windows service | `sldn run` |
| 39 | `sldn.settings` | [the file of settings](settings-sldn-EN.md) | - |
| 40 | `sldn.conf` | the values of `sldd.conf` for the first file of settings | - |
| 41 | `sldn.names` | nodes named by a name, not by an address | - |
| 42 | `sldn.log` | the journal | - |
| 43 | `soldo.tone`, `sldn.screen` | a success, trouble or a detail: the colour of a line in the window | - |
| 44 | `sldn.version` | what program it is | `version` |
| 45 | `sldn.firewall` | the port of the node in the Windows firewall | - |

If there is little time, read `soldo.tx`, `soldo.block`, `soldo.signature`, `soldo.judge`, `soldo.chain` and `soldo.sync`. For `soldo.curve` and `soldo.signature` the headers are enough: the main thing is
said there, and the code is formulas.

The two slow hashes, `soldo.cryptonight` and `soldo.argon2`, are interesting by themselves, but `soldo.work` is enough to understand a node. The rest serves the others and need not be read: `soldo.field` and
`soldo.scalar` (the arithmetic under the curve), `soldo.wide` (multiplication that loses no digits), `soldo.report` (counting complaints), `soldo.coins.memory` (the book of coins in memory, for a run),
`soldo.show` and `sldn.console` (output to the screen), `soldo.checkpoints.data` (a table).

## 1. A coin

There are no accounts and no balances in the chain. There are coins: a sum and a one-time key. Whoever knows the secret half of the key is the owner.

- **There is no address in the chain either.** The sender takes the address of the receiver and a random number and derives a new key from them, a separate one for every coin. From outside nobody can see that two
  coins belong to one person.
- **The number of a coin** is its place among the coins of the same sum: `1.000000 SLD, the coin #12123237`. It is named by its sum and number.
- **The term**: a coin cannot be spent before it. The reward of a miner ripens for 18 blocks, and for 12 after block 14 500 000.

Where: `TzOutput` in `soldo.tx`; the shelves by sums are `TzCoinBook` in `soldo.coins`.

## 2. A payment

A payment destroys some coins (inputs) and creates others (outputs). The difference is the fee.

```
in  1.000000 SLD, one of 10: #89111 #667922 #1126984 … #12119287
      key image 23008993f34e9b89…
```

This is one input of a real payment. It says: "I spend one of these ten coins, but I will not tell which". Ten coins are a **ring**: one is ours, nine belong to others and are taken at random. The signature
proves that the owner of one of the ten has signed.

**The key image** closes an obvious hole: if nobody sees which coin has been spent, why not spend it twice? The image is derived from the secret key of the coin and is always the same for it. The coin cannot be
found by the image, but a node notices the second image that is the same and refuses.

That is why a node remembers all the images of the whole history, 15 million of them, and never strikes a coin out of the book: any of them may have been spent, or not.

Where: `TzInput`, `TzTx` in `soldo.tx`; `RingFault` in `soldo.rules`; `Spend` in `soldo.coins`, the table `spent` in `soldo.store`.

## 3. A key and a signature

A secret key is a number. A public one is a point of a curve: a special base point "added to itself" that many times. To get the point from the number is easy, to find the number from the point is something
nobody can do. So the public key may be shown to everybody.

To sign a payment is to prove that you know the number without telling it. It is made as a circle that only the one who knows the number can close.

**A ring** is the same circle drawn through the keys of all ten coins. It is enough to close it in one place, and nobody sees in which: all the links look alike. The key image is woven into the same circle, so
nobody can slip in another one.

A node checks three things:

1. **the key of a new coin is a point of the curve.** Only half of the random numbers will do; nobody could ever spend a coin on a bad key;
2. **the image is from the main subgroup.** Otherwise one could add a special point to it and get a second image of the same coin, that is, spend it once more. It is checked from height 385 000 on; there are no
   such images in the chain below it either;
3. **the circle is closed.** A millisecond and a half for a ring of ten: more than everything else in a payment together, so this comes last.

There is one wrong signature in the chain: block 3 806 175, March 2020, 0.000070 SLD. Nodes did not check signatures then. It is written in `soldo.params` as the only exception, by its height and hash. To see it:
`rules 3806175 rings=1 from=3806175`.

Where: the headers of `soldo.curve` and `soldo.signature`; `RingSignatureFault` in `soldo.rules`.

## 4. A hash

A hash is a fingerprint of data, 32 bytes long. Payments and blocks are called by it, and it links them together: a block keeps the hash of the previous one. Change a byte in an old block, and its hash becomes
another one, the next block does not point to it any more, and so on to the very end.

For the hash to be the same for everybody the bytes must be the same. That is why `soldo.bytes` is so strict: a number can be written in one way only, an extra zero is an error.

There may be many payments in a block, but only one number goes into the hash of the block: the root of a tree into which the hashes of all the payments are folded pair by pair.

Where: `soldo.hash` (`HashOf`, `TreeRoot`), `soldo.bytes`.

## 5. A block

A block is a header, the payment to the miner and a list of the hashes of the other payments. It answers the only question: **what happened earlier**.

A miner looks for a number (`nonce`) that makes the slow hash of the block small enough. There is no other way than to try: the block that has been found is the proof of the work done. To check it takes one hash,
to find it takes as many of them as the difficulty is, on the average.

The work in Soldo is done for an **outer block** with a mark inside, the hash of ours. It was meant for mining together with another coin; there is no real second coin behind it, but the form is obligatory. The
details are in the header of `soldo.root`.

## 6. The way of a block through a node

`TzJudge.Judge` in `soldo.judge` is what all the rest has been written for. A node has got a block and asks in this order:

1. **Can it be read?** An extra byte, a promise longer than the data, an unknown tag: refused. This is before the court, while reading: `soldo.block`, `soldo.tx`
2. **Is it our chain?** The previous hash is that of our last block. At the height of a checkpoint the hash must be the given one. `CheckLink`
3. **Is the form right?** The version by the height, an outer block not thicker than 2 KB and with the mark of ours, one input and the right term in the payment to the miner. `CheckForm`
4. **Is it not from the past or from the future?** The time is not before the middle of the last thirty and not more than seven minutes ahead of the clock of the node. `CheckTime`
5. **How much work has to be asked of it, and has it been done?** The difficulty from the times of the past blocks, then the slow hash. `CheckDifficulty`
6. **Are the payments good?** One by one: the payment itself, the rings, the images, the signatures. New coins get their numbers. `CheckTransactions`
7. **Has the miner taken exactly what is due?** The reward by the lottery, the fine for the size, the fees. `CheckMoney`
8. **Remember** the hash, the time, the work, the size: the next block will ask for them. This is not the court any more: `soldo.tail` and `soldo.store`

The order is not accidental. What is cheap goes before what is expensive: a stranger must not keep the node busy for long by sending rubbish. And new coins get into the book after all the payments of the block have
been checked: a coin cannot be spent in the block where it has appeared.

There is one judge, and two call it. The node (`soldo.chain`) drops a block at the first fault. The run (`soldo.walk`) writes the fault down and goes on: it checks not the blocks but the rules themselves. So if they
agree on 14 million old blocks, this tells about the new ones too: the same code judges them.

The slow hash and the signatures take almost all the time of a node. They are not checked in old blocks: below the last checkpoint the hash answers for the block. The run skips them by default too, and checks as many
as it is asked for: `rules rings=100 works=1000` is every hundredth ring and the work of every thousandth block.

## 7. Money

New coins appear only as the reward of a miner. The usual one is 1 SLD, but it is multiplied by a lottery: seven hexadecimal digits are taken from the hash of the previous block, and the more of them are the same,
the bigger the factor is, from 1 to 100 000. The average is 2.15.

A node counts by itself how many coins have been issued and writes it next to every block: 279 315 236.960146 SLD after block 14 365 612.

Where: `soldo.money`. The history of the rules is in the header of `soldo.params`: the premine, a thousand premium blocks, the reward made a hundred times smaller, the fork.

## 8. Difficulty and work

If blocks come more often than every 20 seconds, more work has to be asked for. Every node counts the difficulty by itself, from the times of the past blocks.

There have been two formulas, the third begins to work at the fork. The first one lived until block 24 000 and is needed all the same: a new node checks the chain from the beginning. All three are in
`soldo.difficulty`, and the comment of each says what is wrong with the one before.

**The proof of work.** The slow hash of a block, read as a number, must be less than 2^256 / difficulty. The program shows it in the line `work`, and how many times better it is than needed. The hash is
inconvenient on purpose: it needs megabytes of memory and wanders all over them, so that a special chip has no advantage over an ordinary computer. Before the fork it is CryptoNight with 2 MB, but with a walk eight
times shorter than usual; after it, Argon2d with 4 MB.

**The work of a chain** is the sum of the difficulties. It decides between two branches, see section 10.

## 9. The store

It is not enough for a node to put the blocks on the disk. Every new payment asks: is there such a coin, has there been such an image? Nobody can look for it in fourteen gigabytes of blocks, so there is an **index**
next to them, an SQLite database. There is nothing in it that is not in the blocks themselves: it is the same knowledge laid out so that it can be found.

| Table | Searched by | What is found |
|---|---|---|
| `blocks` | height or hash | where the block lies in the file |
| `payments` | hash of a payment | which block it is in |
| `coins` | sum and number | the key of the coin, its term, its block |
| `spent` | key image | the fact itself: there has been one |

The database is an ordinary one: `node.db` can be opened and looked at with any program for SQLite.

**To take a block off** is to read it and to remove from the tables what it brought. No separate record of "how it was before" is needed: the block itself has everything. The command `rollback 100` does it a
hundred times, and the neighbours will send the same blocks again.

**A bad block** is found out when a part of it is already in. Before every block a mark is put in the database, and everything after the mark is undone at once, instead of remembering what has been done.

**A power cut.** Changes gather in memory and go to the disk together: first the blocks, then the database. If it breaks in the middle, the file of blocks has an extra tail the database does not know of; it is cut
off at the start. The opposite order would be a disaster: the database remembers a block that is not there. A few last seconds are lost, the neighbours will send them again.

**The disk has failed.** It may be full, or unplugged, or another program may have locked the file. Now the node does not know what has got into the database and what is only in its own memory, and a new block would lie upon a hole. So it writes nothing any
more and closes at once (`EzDisk`). What has been saved is whole, and the next start goes on from it.

Where: `soldo.store`. The methods are read in pairs: `Push` and `Pop`, `Mark` and `Return`.

## 10. Branches

Two miners may find a block almost at the same time. A half of the network gets one first, the other half gets the other, and both are right. The next block decides: whichever it is attached to has more **work** from
then on. The nodes on the other branch have to switch.

`TzChain.Take` in `soldo.chain` looks where the block points to:

- **to our last one**: the court and the record. It is almost always so;
- **to another one we know**: this is a branch. The block stays in memory, its form, time and work are checked. The rings cannot be checked: the book of coins describes our chain and not that one;
- **to one we do not know**: we have missed something. Asking the neighbours is the business of `soldo.sync`, the next section;
- **we have it already**, or it is **bad**: that is all.

**The switch.** A branch has gathered more work: the node takes its own blocks off down to the fork and puts the blocks of the branch one by one, now with the full court. If one of them is bad, everything goes back to
what it was, and that block and all above it are forgotten. If it has worked, our former blocks become a branch themselves: the network may still change its mind.

**Why a reward ripens for 18 blocks.** A coin received in a block that has been taken off disappears. If it has been spent by then, that payment disappears too, and all that follow it. So a fresh reward cannot be spent,
and a branch that has parted deeper than these 18 blocks is not taken by a node, however much work there is behind it. A shop waits for confirmations for the same reason.

**A checkpoint** is stronger than work: a node never goes back below it. The checkpoints are built into the program, and one's own can be added in `checkpoints.txt` in the folder of the node, a line for each, the
height and the hash.

Until the fork there is one more strange rule: a branch that lacks even one of our payments is refused. Why it does harm is told in the header of `soldo.chain`; it is gone from block 14 500 000 on.

## 11. The network

Until now a node could do everything alone. But the chain is common only because the nodes tell it to each other. There is no main server; every node has **neighbours**, a dozen and a half of others it is connected to,
and this is enough: a new block goes round the whole network in seconds.

**A parcel and an envelope.** Bytes go along the wire. A parcel is a set of names and values, somewhat like an ini file. An envelope is 33 bytes in front of it: how many bytes follow and what it is about.

**Meeting.** The one who has come introduces itself first: what my network is, how many blocks I have, which one is the last. The answer is the same, and the addresses of other nodes the answering one knows. Before
they have met, a node talks of nothing except "are you there?".

**Catching up.** The most important conversation:

```
we:        my last block is this one, before it this one, then 4, 8, 16… back, and the first one
neighbour: of these I know that one; after it I have these, up to ten thousand hashes
we:        give me the blocks with these hashes, 256 of them. And 256 more. And more
neighbour: here you are
```

The list with growing gaps solves a tricky problem: how to find a fork in a chain of 14 million blocks having sent two dozen hashes. If we are on another branch, the block before the fork will be the common one, and the
neighbour will send its branch; whether to switch is for `soldo.chain` from the previous section to decide.

The neighbour is not trusted in anything. Every block goes through the same court, the hash of each is compared with what has been asked for, and "how many blocks I have" is only a promise. If it has sent something
bad, we do not talk to its address for ten minutes.

An old program is an exception: it does not know of the fork at the block 14 500 000 and builds a chain of its own by the former rules. Its blocks are not taken either, but it is remembered by the number a node chooses for itself at every start, and
not by the address: a new program often works on the same computer, and it has done nothing wrong.

**A new block.** It has come, it is good, it has continued the chain: we pass it on to everybody except the one who has sent it. If we do not know the previous one, we are behind and have to catch up.

**The address book.** Addresses from stories are "hearsay" and are not passed on. The proven ones are those we have talked to ourselves. Without this difference one liar would fill the books of the whole network with
invented addresses. A node calls a guest back by itself: if the guest answers on the port it has named, others may be told about it.

**The very first neighbour.** A new node has an empty book and nobody to ask. For this there are **seed nodes**: a few names written in the program. They are called only when there is nobody else to call, and tell about the others. A name and not an address,
because an address changes; `sldn.names` asks what is behind the name again and again.

**Blocks that are here already.** If there is an `sldd` on this computer, it has the whole chain in the file `chain.data`, and there is no need to download it for the second time. The node is told that folder and reads the file from the beginning, block
after block. The file is trusted no more than a neighbour: the court is the same. The node does not copy such blocks, it remembers where they lie, and compares the hash every time it reads one: the file is not ours, and anything may happen to it. It leaves
the last ten megabytes alone, because an `sldd` that is still working may take those blocks off and write others over them. They come from the neighbours, like everything after them. Where: `soldo.adopt`, `TzBlockStream` in `soldo.chainfile`.

**One thread thinks, the others carry.** There are many connections, and each waits for its own, so a neighbour has two threads: one reads, one writes. But only one thread touches the chain and the neighbours, the
thread of the node. The others put events into its queue: "bytes have come", "a neighbour has gone". This is exactly how the main thread of a VCL program lives with its messages, and for the same reason: there is no
need for locks, nor for guessing who is changing what now. It takes the blocks that wait for the court one by one, between the events, and so it answers the neighbours even while catching up.

Where: `soldo.sync` and `soldo.node`, the headers. To try: `[net] testnet=1` and two nodes on one machine; `tools\net-test.ps1` does it by itself, together with two real C++ nodes.

## 12. The queue of payments

Somebody has pressed "send". The wallet has made a payment, signed it and given it to a node. The receiver has no money yet: a block will move it, and until then the payment waits in the **queue**, in the memory of
every node that has heard of it.

A node judges the payment by the same court as in a block, puts it into the queue and tells the neighbours; they do the same. In a few seconds the whole network knows of the payment, and any miner can take it into a
block. When the block is out, its payments leave the queue.

The rules of the network say nothing about the queue. Every node has its own, and they need not be the same: it is a draft. So here a node may be stricter:

- **a fee**, any at all, a millionth of SLD is enough. Otherwise the queue could be filled for nothing. There are two exceptions: a payment that gathers small coins into big ones, and short messages that name the hour
  of their own death;
- **one coin, one payment.** If there have come two with the same key image, the first one stays. So the receiver who has seen a payment in the queue is not rich yet: another one may get into the block;
- **four hours**, and the payment is forgotten. The coins have not gone anywhere, their owner still has them;
- **ten thousand payments and 64 MB.** If it is full, those who pay less for a byte are pushed out.

**The branch has changed**: the payments of the blocks that have been taken off return into the queue. Otherwise somebody who has already seen their payment in a block would lose it through no fault of their own.

Where: `soldo.pool`. The court over one payment is `TzJudge.JudgePayment`: put it into the book of coins, see whether anybody objects, and undo it by the mark.

## 13. A new block

A miner does not make a block from nothing: a node gives it a **template** (`soldo.template`) that has everything except the work.

1. **Payments** from the queue, first those that pay more for a byte, and not more than a quarter thicker than usual: thickness is fined.
2. **The reward**: the lottery plus the fees. Take one unit more, and nobody will accept the block. So it is counted by the same code that checks it later.
3. **For whom.** The coin is written not to an address but to a one-time key derived from it, see section 1. The owner of the address has the secret half of the view key and recognizes the coin by it.
4. **The mark** in the outer block, see section 5.

There is a funny loop here. The reward depends on the size of the block, and the size on the reward: `1.23` is two digits, two coins and fewer bytes than `1.234567`. So the block is put together, measured and, if the size
is different, put together again.

Then come the **attempts** (`sldn.miner`): write a number in, count the slow hash, compare. With the difficulty of 120 669 our chain ends with, it takes that many attempts on the average. If the chain has grown, the
template is good no more and a new one is taken.

**The block that has been found** goes the same way as a stranger's: `TzNode.TakeOwn` gives it to the court. A node does not trust itself either.

## 14. A node without neighbours

The internet is gone. The node does not know it: simply nobody tells it anything. If it mines meanwhile, it builds a branch of its own that nobody sees. In an hour the connection comes back, the branch turns out weaker than
the common one, and the rewards in it are lost. And if it is deeper than eighteen blocks, the node will not leave it any more (section 10) and will stay alone for ever.

Therefore:

- **no neighbours, no mining**;
- **no neighbours for five minutes, and the difficulty is as if one computer kept the whole network**: the node takes up to a hundred last blocks off, but not below a checkpoint, and begins anew. Once only: the network may
  really have become so small.

The rule is new and was invented for the C++ node; here it is repeated. Where: `soldo.lone`.

## 15. A wallet

**A wallet is a separate program**, and it has no chain. A node, in its turn, knows no keys. This is how they talk:

```
wallet: the last block I have seen is this one. What is new?
node:   here are the blocks
        (the wallet looks for its coins in them by itself and tells the node nothing of them)
wallet: give me ten coins at random of each of these sums, for a ring
node:   here are the numbers and the keys
        (the wallet hides its own among them and signs)
wallet: here is a payment
node:   taken
```

So the node stays in ignorance, and the wallet stays small. But there is something a stranger's node learns all the same: the address the payment has come from. So one's own node is better than a stranger's.

The questions and answers are in `soldo.rpc`, without any network. `sldn.http` brings them: the smallest HTTP that will do, on bare sockets. The thread of the node answers, that very only one, and so no answer is ever bigger
than eight megabytes.

**A page of a stranger.** The port is open for this machine only, but there is somebody to knock even here: any page in a browser can send a request to 127.0.0.1. The header `Origin` gives it away, a wallet does not send it.
Such requests are refused.

## 16. Without a window

A node is useful to the network as long as it is on. `sldn` without any words works in a window and listens to commands, `sldn run` is the same without a prompt, until Ctrl+C. `sldn service install` makes it a **service**: it starts together with Windows, before anybody has logged in.

The service does not work as the system but under an account of its own, `NT SERVICE\sldn`, that has rights to the folder of the node and to nothing else. A node listens to strangers all day long; should there be a hole in it,
the one who gets in will have the chain that everybody knows anyway, and not the whole computer.

**What the node is busy with.** It has five stages: it looks for neighbours, takes the blocks of `sldd`, catches up with the network, is level with everybody, is left alone. When the stage changes, there is a line in the window. The colour tells how things are going:
light blue is a new stage, green is what has come off, red is what has not, violet is a block of our own, blue is another branch, yellow is what is worth a look, grey is details. The one who speaks decides it (`soldo.tone`), and the window paints it (`sldn.screen`). In the journal there is a word instead of a
colour: `step`, `ok`, `ERROR`, `WARN`, `branch`. The command `stat` shows everything at once, and `connects` shows the neighbours.

**How to talk to a service?** It has no window. So the program is started once more with a command, `sldn status`: it sees that another copy holds the folder and asks that one through the door for wallets. The chain is still read and changed by one program
only.

Where: `sldn.service`. The journal is `log` in the folder of the node.

## 17. Why we believe that this is right

- **The real chain.** Next to each of the 14 365 613 blocks the C++ node has written what it had counted itself: the size, the work, the sum of coins, the numbers. The command `rules` counts it again and compares. One wrong
  formula would give millions of complaints.
- **Checkpoints.** 533 hashes, all of them match. `checkpoints`
- **Signatures and work.** Of 15 million rings 306 579 have been checked, every fiftieth, and the work of 28 732 blocks, every five hundredth. One signature is wrong, that very one of 2020. With an error in the formula not
  a single ring would match.
- **The C++ node as the judge.** What has never been in the chain (the fork, huge blocks, damaged data and signatures) has been asked of its own code: 52 166 questions, all the answers are the same. `tests\soldotest.dpr`
- **The queue and the templates against the C++ node.** 1367 steps: both get the same payments and blocks, and the answers and the templates of the next block are the same.
- **Answers to wallets.** The same 1076 questions to both nodes on one chain, the answers are the same. `tools\net-test.ps1`
- **The real wallet**, `sldw`, makes two wallets, mines and pays, and the payment gets to the C++ node through ours. `tools\wallet-test.ps1`
- **Reference values of 2014.** The answers of the curve match the hashes taken from the old code the network has been working on from the beginning.
- **Damage.** One bit turned over in a random place of the chain: noticed 200 times out of 200. And damage to the code itself, one broken line at a time in a copy of the project: 155 of them, all noticed.
  `tests\mutants.pl`
- **The laboratory.** There are no branches in a chain that has been kept: only the winners are left. So `tests\soldolab.pas` mines little chains itself, with branches, rollbacks and seventeen kinds of deceit, and the real
  core of the C++ node gets the same blocks in the same order. 1521 steps, and the answer, the height and the last block are the same at each of them.
- **The same end, the same database.** However many switches and rollbacks there have been, the tables must be the same as those of a node that has got the same blocks in order at once.
- **The town.** The network is checked without a network too: `tests\soldotown.pas` builds a dozen nodes in memory, with wires and clocks of its own. The town is cut in two, houses burn and are built, strangers send damaged
  things, and when everything has calmed down, everybody has the same chain. Everything a neighbour can deceive with is there as well.
- **Two C++ nodes and ours between them.** They do not know of each other, but the blocks of one get to the other, and branches that have parted come together. `tools\net-test.ps1`
- **The real chain over the wire.** A new C++ node has taken 529 thousand blocks from ours, a new one of ours 368 thousand from a C++ node, the hashes are the same.
- **Power cuts.** The node is killed at a random moment twelve times in a row, and every time the chain is whole and goes on.
- **A real power failure.** It happened twice while the node was taking the chain from `sldd`; both times the database was whole, and the node went on from the last saved block.
- **The live network.** Since January 1, 2027 `sldn` connects to real nodes.

## What is not there yet

Asking the router to open the port (UPnP).
