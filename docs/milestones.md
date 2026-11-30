# Speaker Gremlins — Milestone Roadmap

Each milestone is a single learning unit with one clear concept,
one observable behavior, and one commit.

---

## Milestone 0 — Skeleton and first message [DONE]

**Concept: process boundaries and raw sockets**

Before anything interesting happens, you need two processes that can actually
talk to each other. This milestone is about getting the plumbing right.

**You will build:**
- A minimal coordinator process that sends one UDP message
- A minimal speaker node that receives it and prints it

**You will learn:**
- The difference between `SOCK_DGRAM` (UDP) and `SOCK_STREAM` (TCP)
- Why `bind()` matters for the receiver but not necessarily the sender
- What a "port" represents in terms of process addressing
- How to run two Python scripts at once and see them exchange a message

**Experiment:** Can you make the coordinator send 10 messages and have the node
print each one with its arrival timestamp?

**Commit message:** `m0: two processes exchange a UDP message`

---

## Milestone 1 — Structured messages and timestamps [DONE]

**Concept: wire format design and latency measurement**

A raw string is not a protocol. This milestone introduces message structure
and asks: if both ends have a clock, can you measure how long a message took?

**You will build:**
- A message format with: `type`, `seq` (sequence number), `sender_ts` (when sent)
- A receiver that logs: `seq`, `sender_ts`, `recv_ts`, `delta`

**You will learn:**
- Why sequence numbers exist (ordering, deduplication)
- What "latency" means: the one-way delay between send and receive
- Why measuring latency with two clocks on two different machines is unreliable
  (and why it is still useful on a single machine)
- The difference between `time.time()` (wall clock) and `time.monotonic()` (no jumps)

**Key question before you implement:** What is the minimum set of fields every
message in this system needs? Think about it, then we discuss.

**Commit message:** `m1: add message structure, sequence numbers, and latency logging`

---

## Milestone 2 — Three nodes and heartbeats [DONE]

**Concept: failure detection via heartbeat timeouts**

You cannot detect a missing node unless you expect to hear from it regularly.
This milestone introduces heartbeats — and the timeout that makes silence meaningful.

**You will build:**
- Three speaker node processes, each sending a heartbeat every N seconds
- A coordinator that tracks "last heard from" per node
- A coordinator that prints a warning when a node goes quiet

**You will learn:**
- What a heartbeat is and why it is a fundamental primitive in distributed systems
- The tradeoff between heartbeat frequency (fast detection vs. traffic)
- Why the timeout value is non-obvious: too short → false positives, too long → slow detection
- What "failure" means from the coordinator's perspective (hint: it cannot see the node directly)

**Experiment:** Kill one node process with Ctrl+C. How quickly does the coordinator notice?
Change the timeout and repeat. What is the right value?

**Commit message:** `m2: three nodes with heartbeats and failure detection`

---

## Milestone 3 — Chaos proxy and packet loss [DONE]

**Concept: packet loss, observable unreliability**

Until now everything has worked perfectly. Now we deliberately break it.
The chaos proxy sits in the message path and randomly drops packets.

**You will build:**
- A simple UDP proxy process that forwards messages between coordinator and nodes
- The ability to configure a drop rate (e.g., 20% of messages are silently discarded)
- Sequence-number gap detection on the receiver side

**You will learn:**
- What a proxy is and why it is useful for network experimentation
- What "packet loss" looks like from the sender's and receiver's perspective
- How a receiver can detect a missing message using sequence numbers
- The difference between "I did not receive it" and "it was not sent" — you cannot tell from one side

**Experiment:** Set drop rate to 50%. Watch the sequence number gaps appear in the node log.
What does the node know? What does it not know?

**Commit message:** `m3: chaos proxy with configurable packet drop`

---

## Milestone 4 — Latency injection and jitter [DONE]

**Concept: jitter, timing sensitivity, and out-of-order delivery**

Packet loss is one failure mode. Variable delay is subtler and often more damaging
to systems that depend on timing.

**You will build:**
- Chaos proxy gains the ability to delay messages by a random amount within a range
- Node logs show inter-arrival timing, not just sequence
- A PLAY command with a target timestamp: "start playing at T=12.430s"

**You will learn:**
- What jitter is: variance in delivery delay, not just the delay itself
- Why a system that expects 50ms delivery can be broken by a message arriving at 200ms
  even if no messages are dropped
- What it means for a playback command to carry an absolute timestamp vs. "play now"
- How out-of-order delivery is possible without any packet loss

**Experiment:** With no packet loss but high jitter (0–300ms random delay),
observe whether nodes all start playing at the same perceived moment.

**Commit message:** `m4: latency injection and jitter; timestamped PLAY command`

---

## Milestone 5 — Clock drift simulation [DONE]

**Concept: local clocks are not synchronized; drift accumulates**

Real devices do not share a clock. Each has its own oscillator that runs at
a slightly different rate. Over time, clocks that started together diverge.

**You will build:**
- Each node process accepts an optional 3rd argument: its clock drift in parts per million (PPM), for example `python src/speaker_node.py NodeB 5004 50`. Leave it out for a drift of 0.
- The node's local clock is simulated as `start_time + elapsed * (1 + drift_rate)`, where `elapsed` is how much `time.monotonic()` has moved since the node started (see `get_drifted_time()` in `src/speaker_node.py`)
- The observer output now shows: `expected_ts | local_ts | error`

**You will learn:**
- What clock drift is and why it is measured in PPM
- Why distributed systems cannot rely on wall clocks without a synchronization protocol
- What NTP does conceptually (without implementing it here; Milestone 7 builds a simple version of the same idea)
- How synchronization error grows linearly with drift rate and time

**Experiment:** Run three nodes with drift values of 0, +50ppm, -100ppm.
After 60 seconds, how far apart are their clocks? Can you predict the answer
mathematically before running the experiment?

**Commit message:** `m5: simulated clock drift per node; drift visible in observer`

---

## Milestone 6 — Node rejoin and state recovery [DONE]

**Concept: how does a returning node catch up?**

A node was isolated (you killed it or the chaos proxy blocked its traffic).
Now it comes back. What does it know? What does it not know? How does it recover?

**You will build:**
- Rejoin detection in the coordinator: a node is marked lost after 2.5s with no heartbeat, and when its heartbeat comes back the coordinator prints `Node X is back online!` (the node never announces that it's back)
- A `STATE_SNAPSHOT` the coordinator sends on its own to the returning node, containing current playback state
- A node that applies the recovered state and resumes

**You will learn:**
- The rejoin problem: a returning node's last known state is stale
- Why "just replay all missed messages" can be expensive or impossible
- What "state snapshot" means vs. "message log" (two approaches to recovery)
- Why idempotency matters: if a node receives a message it already processed, what happens?

**Experiment:** Disconnect a node mid-playback using the chaos proxy.
Wait 10 seconds. Reconnect it. Does it recover gracefully? Does it snap to the
correct position or drift to it gradually?

**Commit message:** `m6: node rejoin with state snapshot recovery`

---

## Milestone 7 — Clock synchronization [DONE]

**Concept: clocks that drift apart can be pulled back together by asking a shared time source**

Milestone 5 showed that each node's clock slowly drifts away from real time.
Nothing ever fixes it, so the error just keeps growing. Real devices solve this
by regularly asking a trusted clock "what time is it?" and correcting
themselves. The tricky part is that the answer takes time to travel, so by
the time it arrives it is already a little out of date.

**You will build:**
- A time request from each node to the coordinator, which acts as the shared time source
- A reply from the coordinator containing its current time
- On the node: note when the request was sent and when the reply arrived, so
  the round-trip time is known
- A clock correction on the node: estimate the coordinator's time right now as
  reply time + half the round trip, and adjust the local clock by the
  difference
- Syncing repeated every few seconds, so drift never has long to build up

**You will learn:**
- Why a cluster needs clock synchronization, and why one sync isn't enough
- How the round-trip time is used to account for the reply being late
- Why uneven delay (slow one way, fast the other) makes the correction wrong,
  and why sync is never perfectly accurate
- How this simple method (Cristian's algorithm) relates to NTP, which uses the
  same idea with more servers and smarter filtering

**Experiment:** Run the cluster and watch the coordinator's `Error` column
for NodeC (-100ppm) before and after syncing is turned on. Does the error go
back to near zero? Does it creep up again between syncs? Then send the time
messages through the chaos proxy with random delay. How far off does the
correction get, and why?

**How to run it:**

1. From the project root, run `python src/run_cluster.py --experiment SYNC`.
   This starts everything with much bigger drift than normal (NodeB +5000ppm,
   NodeC -10000ppm) so it's easy to see, and every node syncs about every 5s.
2. Watch the coordinator's lines for NodeC, e.g.
   `[NodeC] Raw error: -305.2ms | Synced error: -15.5ms`.
   **Raw error** (the clock if it were never fixed) keeps growing, about
   -10ms every second. **Synced error** makes a sawtooth: it creeps to about
   -46ms, then snaps back to about -5ms. NodeC prints
   `[NodeC] SYNC: round trip 0.4ms, corrected clock by +45.9ms` at each sync.
3. Press Ctrl+C to stop.
4. Now run `python src/run_cluster.py --experiment SYNC-DELAY`. Same setup, but
   the proxy holds each time request for a random time up to 0.5s
   (`Forward time request from NodeC (Sync delay: ...ms)`). Heartbeats are not delayed.
5. Watch NodeC again. The SYNC lines now show round trips of a few hundred ms,
   and the synced error lands **ahead** of real time (positive), up to about +250ms.
6. Press Ctrl+C to stop.

**Findings & Observations:**
- **Sync works:** In a 30s SYNC run, NodeC's raw error reached -305ms while its synced error stayed between about -5ms and -46ms. NodeB was the same in the other direction (raw +153ms, synced +7ms). Each sync corrected NodeC by about +46ms, which is how far -10000ppm drifts in ~4.5s.
- **One sync isn't enough:** Between syncs the clock keeps drifting, so the error creeps up again (the sawtooth). Syncing more often makes the teeth smaller.
- **Uneven delay breaks the estimate:** In SYNC-DELAY, only the trip *to* the coordinator is slow. The node assumes the delay was split evenly, so it thinks the reply is older than it really is and sets its clock too far forward. NodeC's synced error ended up between +50ms and +227ms after syncs — worse than the ~46ms it gets with no delay.
- **A busy node makes a bad sample:** NodeC's first sync in SYNC-DELAY had a 1980ms round trip, because the node was sleeping while waiting to play when the reply arrived. It "corrected" by -839ms and its synced error hit -890ms, far worse than doing nothing. The next sync fixed it. Real NTP avoids this by throwing away samples with a long round trip.

**Commit message:** `m7: node clocks sync to the coordinator using round-trip time`

---

## Anchor Experiments

These are the three standalone experiments in the project.
Each one asks a specific engineering question.

---

### Experiment A — The Silence Problem

> **Question:** Can the coordinator distinguish a dead node from a slow node?

Compare a node that is slow with a node that is actually dead.
The `--experiment A` switch sets up the slow one: NodeA stays alive, but most of
its heartbeats are dropped and the rest are delayed by up to 3.5 seconds.
For the dead one, look back at Milestone 2, where you killed a node with Ctrl+C:
the coordinator printed `heartbeat lost` and the node never came back.
From the coordinator's perspective, both nodes go quiet. How do you tell the
difference? What happens if you treat a slow node as dead and send it a
state snapshot?

This experiment surfaces the fundamental tension in failure detection: act too
fast → false positives; act too slow → real failures go undetected.

**How to run it:**

1. From the project root, run `python src/run_cluster.py --experiment A`.
   This starts the coordinator, the three nodes, and a chaos proxy that drops
   70% of NodeA's heartbeats and delays the rest by a random amount up to
   3.5 seconds. NodeA is alive the whole time, just very unreliable.
2. Watch the coordinator. Some gaps between NodeA's heartbeats are longer than
   its 2.5s timeout, so you should see `Node NodeA heartbeat lost`, then
   `Node NodeA is back online!` and `Sent state snapshot to recovered node NodeA`
   when a late heartbeat finally arrives. You will also see `sequence reset` or
   `MISSED` lines, because the delayed heartbeats arrive out of order.
   Why the drops: with delay alone, NodeA sends a heartbeat every 0.5s and each
   one gets its own random delay, so some heartbeat almost always arrives within
   2.5s and the coordinator never declares NodeA lost.
3. Press Ctrl+C to stop.

**Findings & Observations:**
- **Can the coordinator distinguish a dead node from a slow node?** No. In an asynchronous network, silence caused by latency and silence caused by a process crash look identical to the receiver.
- **Observed Behavior:** With 70% of `NodeA`'s heartbeats dropped and the rest delayed by up to 3.5s, some gaps between heartbeats were longer than the coordinator's 2.5s timeout. The coordinator falsely declared `NodeA` dead (`heartbeat lost`). When a delayed heartbeat eventually arrived, the coordinator treated `NodeA` as a newly rejoined node and blasted an unnecessary `STATE_SNAPSHOT`.
- **Playback Impact:** `NodeA` snapped its playback time to resynchronize, which in a real audio cluster would cause audible audio skipping, stuttering, or repeated sections.
- **Out-of-Order Packet Delivery:** In an earlier delay-only run (0% packet drop rate), asynchronous per-packet jitter still caused packets to arrive out of order. The coordinator misinterpreted older delayed packets as sequence resets and subsequent packets as missed/dropped packets.
- **Core Trade-off:** Short timeouts enable rapid failure detection but cause high false-positive rates on congested networks; long timeouts reduce false alarms but leave real node failures undetected for long periods.

---

### Experiment B — The Duplicate Command Problem

> **Question:** What happens when the same PLAY command arrives twice?

Use the chaos proxy's duplicate mode to resend PLAY commands. If nodes are not
protected against duplicates, they will react twice. Design and implement an
idempotency mechanism (sequence numbers, or a "last applied seq" field) and
verify it handles duplicates correctly. Then deliberately break it to observe
what goes wrong.

This experiment teaches idempotency, at-most-once vs. at-least-once delivery,
and why these properties are hard to guarantee across a network.

**How to run it:**

1. From the project root, run `python src/run_cluster.py --experiment B`.
   This starts the coordinator, the three nodes, and a chaos proxy that sends
   every PLAY command twice (`--duplicate 1.0`). PLAY goes from the coordinator
   through the chaos proxy to each node, so the proxy can copy it.
2. Watch the output. You should see:
   - The proxy, for each node: `Relay PLAY to port 500X`, then
     `Duplicate PLAY to port 500X`.
   - Each node, once: `Received PLAY command, scheduled for: ...`
   - Each node, about 2 seconds later: `Drop redundant PLAY command (seq 1). Last applied: 1`.
     It's late because the node sleeps until play time before it reads the copy.
3. Press Ctrl+C to stop.
4. **Optional, break it:** in `src/speaker_node.py`, comment out the `cmd_seq`
   check in the PLAY handler (the `if msg["cmd_seq"] <= last_applied_seq:` block)
   and run step 1 again. Each node now prints `Received PLAY command` twice:
   it accepts the copy. It doesn't print `PLAYING NOW!` a second time only
   because the play time has already passed, which is luck, not protection.
   Undo the change when you're done.

**Findings & Observations:**
- **What happens when the same PLAY command arrives twice?** With `--duplicate 1.0`, the chaos proxy relays each PLAY to its node, then sends an exact copy. Both copies carry the same `cmd_seq` (1).
- **With protection (normal run):** Each node accepts the first PLAY (`Received PLAY command`) and plays once. About 2 seconds later it drops the copy with `Drop redundant PLAY command (seq 1). Last applied: 1`.
- **Why the copy is dropped late:** The node sleeps until play time inside its receive loop, so the copy waits in the socket until the node wakes up. While it sleeps, the node can't hear any other message either.
- **Without protection (break it):** With the `cmd_seq` check commented out, each node prints `Received PLAY command` twice: it accepts the copy. It doesn't play twice only because the play time has already passed by the time it reads the copy. That's luck, not design. If the copy arrived before play time, the node would schedule playback twice.
- **How it's protected:** The coordinator numbers each command (`cmd_seq`, always going up). Each node remembers `last_applied_seq` and drops anything at or below it.
- **Key takeaway:** Networks can deliver the same message more than once (retries, duplicates). The receiver must make sure that handling a message twice has the same result as handling it once. This is called idempotency.

---

### Experiment C — The Returning Stranger

> **Question:** A node rejoins with a conflicting view of the world. Who wins?

Isolate a node. While it is isolated, update the coordinator state (seek to a
new position, change playback speed, etc.). When the isolated node reconnects,
it carries stale state. Design a conflict resolution rule. Does the coordinator
always win? What if the coordinator itself crashed and was replaced?

**How to run it:**

1. **Terminal 2:** from the project root, run
   `python src/run_cluster.py --experiment C`.
   It prints a reminder and waits for you to press Enter. Nothing starts yet.
   This setup tells the chaos proxy to forward NodeA's heartbeats for 5 seconds,
   drop them for the next 10 seconds, then forward them again. It does not
   start the coordinator.
2. **Terminal 1:** start the coordinator on its own with `python src/coordinator.py`.
   It runs on its own so you can restart it later without stopping the nodes.
3. Go back to **Terminal 2** and press Enter. The chaos proxy and the three
   nodes start now, so the times below count from this moment.
4. Watch the coordinator. You should see:
   - About 7-8s: `***CLUSTER STATE CHANGED: Coordinator bumped state to version 2***`
     followed by `Node NodeA heartbeat lost`. This is the "update the coordinator
     state" step. It happens on its own.
   - About 15s: `Node NodeA is back online!`
   - NodeA prints `CONFLICT: Local version 1 is stale! Adopting coordinator version 2`.
5. **Coordinator crash:** once NodeA is back, press Ctrl+C in Terminal 1, then
   start the coordinator again with `python src/coordinator.py`. Watch what the
   three nodes print in Terminal 2.
6. Press Ctrl+C in both terminals to stop.

This experiment is a direct entry point into consensus problems. You do not need
to implement Raft. But after this experiment you will understand intuitively why
Raft exists.

**Findings & Observations:**
- **A node rejoins with a conflicting view of the world. Who wins?** The entity with the higher state version (or term number). State versioning creates a deterministic conflict resolution rule.
- **Observed Behavior:** While `NodeA` was isolated via network packet drops, the coordinator declared `NodeA` lost, bumped cluster state to `version = 2` (simulating track advancement), and continued playback. When `NodeA` reconnected, it received `version = 2`, detected that its local `version = 1` was stale (`[NodeA] CONFLICT: Local version 1 is stale! Adopting coordinator version 2`), and resynchronized its playback.
- **Does the coordinator always win?** No. After `NodeA` came back at `version = 2`, the coordinator was stopped with Ctrl+C and started again. The restarted coordinator forgot everything: it starts again at `version = 1` and its command counter starts again at `cmd_seq = 1`.
- **Observed Behavior After Coordinator Restart:** All three nodes rejected the new coordinator's PLAY with `[NodeX] Drop redundant PLAY command (seq 1). Last applied: 1`. It was rejected by the **sequence check**, not the version check. The node checks `cmd_seq` first, and since every node had already applied seq 1 from the old coordinator, the PLAY was dropped before the version check (`REJECTED PLAY: Local version > incoming version`) ever ran. NodeB and NodeC (still at `version = 1`) rejected it for the same reason.
- **Why it matters:** The nodes protect themselves from going backward, but now the whole cluster ignores the restarted coordinator. The cluster is stuck *ahead* of a coordinator that has lost its memory. Fixing this means the coordinator has to learn the highest version and `cmd_seq` the nodes have (or save them to disk) before it sends commands.
- **Foundation of Consensus (Raft/Paxos):** This mechanic demonstrates why distributed systems rely on monotonic term/epoch numbers. It provides a formal, decentralized method to resolve split-brain scenarios and stale state divergence across partitioned networks.

---

## What we are deliberately not building (yet)

- No leader election
- No Raft, Paxos, or any consensus protocol
- No distributed database
- No authentication
- No production-quality retries or exponential backoff
- No audio

These are not scope decisions. They are ordering decisions.
You can add them once you understand the problems they solve.
