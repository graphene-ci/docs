---
sidebar_position: 2
title: Resources
sidebar_label: Resources
---

# Resources

## Declaration returns a handle

Declaring a resource is an ordinary function call in the pipeline. It
returns a **handle** immediately, without blocking; the record is
created and the real resource converges in the background:

```mermaid
sequenceDiagram
    autonumber
    participant P as pipeline code (run)
    participant S as server
    participant E as record (entity)
    participant X as reality

    P->>P: declare resource → handle, immediately
    P->>S: declaration (spec, owner, labels)
    S->>E: create the record<br/>(exists — attach, not a duplicate)
    E->>X: create / converge the real resource
    E-->>E: phase: creating → ready
    P->>S: handle.Ready — first read
    S->>E: state
    E-->>P: outputs
    Note over P: subsequent Ready calls — the same outcome, no waiting
```

The outputs of a resource are reachable only through `Ready`: the
first read waits for convergence, and a readiness failure fails the
run at that point. An unready resource is impossible to use by
construction. Code that wants the error in hand calls `TryReady` — the
same operation returning the error as a value instead of failing the
run.

## The record lives a lifecycle

Every resource is backed by exactly one record. Its phase is visible
at any moment:

```mermaid
stateDiagram-v2
    [*] --> creating
    creating --> ready: converged
    creating --> create_failed
    ready --> ready: reconcile / drift-heal
    ready --> deleting: owner died / explicit delete / TTL expired
    deleting --> deleted
    deleting --> delete_failed
    deleted --> [*]
```

The record is a live process: while the resource exists, it
periodically reconciles the observed state against the desired one.
Disappearance and divergence are a reason to recreate or converge;
what counts as divergence is the resource library's knowledge.

A record is a workflow, and its history is kept for the whole retention.
What a periodic check returns decides its size: a check returns what it found
out — a judgement, a status, a cursor — never the object it looked at. A
Kubernetes record checks an unchanged object for about 1.3 KB of history; an
earlier version carried the object itself, 21 KB per check.

The entries of the kind dictionary are long-lived, and every continuation of
their history carries the whole description of the kind again. They audit
themselves once an hour; a manifest landing and a pipeline's deletion ask them
for an audit at once. The `records` count of a kind entry is as of its last
audit.

## Every resource has one owner

The owner is the one a resource dies with: another resource, a run,
or the stand. Exactly one; by default — the run that created it.
Owners form a tree, declared with `Parent` and `Children` and changed
by transfer:

```mermaid
flowchart TD
    RUN["run"] --> NET["network"]
    NET --> SUB["subnet"]
    SUB --> VM["vm"]
    RUN -.->|"transfer + lifetime"| ST["stand"]
    ST --> ART["artifact<br/>TTL: 24h"]
    style ST stroke-dasharray: 5 5
```

Deleting an owner deletes its whole subtree, deepest first: the vm
before the subnet, the subnet before the network. Siblings — records
under one owner — go down together: four vms under one subnet take the
time of one. A dependency between records is an ownership edge; two
records that must not be deleted at once belong one under the other.
A cancelled or crashed run is a death like any other — its subtree goes
down the same road, and the run closes as soon as its subtree is gone:
a machine executor whose agent no longer answers (its vm deleted a
moment ago) is collected later and does not hold the run. A record whose
declaration FAILED is closed, but what was declared under it is not: a
run's teardown walks the run's closed records as well and takes down
everything still alive under them — machines under a network the cloud
refused are not left running.

Teardown waits for a record only while a worker serves its queue. A record
whose queue nobody polls for five minutes is buried — terminated, with the
reason on it: on a machine that went away there is nothing left to remove,
and waiting for an executor that cannot come would never end. The server's
own queue is always served. A record that cannot run is buried, whatever
serves its queue. One whose history no longer replays under the current
code fails every workflow task, and would fail every retry: its delete
terminates it at once, with the reason on it. One whose tasks fail for
another reason is given the grace after its delete, and terminated when a
task has failed since and none completed. A buried artifact record takes
its bytes with it: where it keeps them is read from the first event of
its history.

Such a record cannot be asked anything, and nothing asks it. `graphenectl
delete` reads the record first, to say that it is already deleted or
already finished; when the record cannot be read, it goes on to the door.
The door's delete handler checks whether the record sits on a leased
stand, and a stand whose tasks keep failing is taken as holding no lease
— a lease is a command, and none runs on it. Once the record's workflow
is over, the door answers "no record" for it, as it does for a completed
one, so a waiting client sees the delete finish. An
agent takes its machine's queues with it: when
an agent record is deleted, everything still running on that machine is
deleted first, whoever owns it, while the machine can still be served. A run
that is over can be deleted through the API — `graphenectl delete run/<id>`
takes down what it left behind; a running one is cancelled and tears itself
down. Everything that ends a run is a task of the run's own workflow, the
cancel included: a run whose queue no worker serves cannot carry it out,
so a cancel or a delete of such a run ends it at once, and what it left
behind is taken down the same way. The server does the same by itself for
an owner that is over with records of it alive: a run (Temporal ends a
run at its history limit exactly so) or a stand (one that could not run
is buried). On its tick it finds the records of such an owner and tears
them down; an owner Temporal no longer knows, closed past its retention,
is over. And
it ends runs nobody serves: a run whose queue has had no worker for an
hour is buried like a record. The hour is counted from the moment the
queue is first seen without a worker, and a worker that comes resets it,
so a run waiting for a machine that is still being made keeps its place.
A record handed to a stand is the stand's and is not touched.

The wait for a record follows that record's own run, never its name: names
are reused run after run, and a record born under the same name while the
first one goes is another one. Waiting for the name once held a stand's
whole cleanup until the new record closed in its turn.

Two principles hold everywhere:

- **Ownership is given away — never taken.** A transfer is performed
  by the current owner's side; nothing can claim a resource for
  itself.
- **What is not yours cannot be burdened or given away.** A foreign
  resource can be *attached* — recognized and read like any handle —
  but an attached resource cannot be a parent or a child.

## Outliving the run

By default a run's resources die with the run. The only way to
outlive it is an explicit transfer — to another resource, or to the
pipeline's **stand**: the permanent owner every pipeline has. A
transfer moves the resource together with its subtree and may set a
**lifetime** — when it expires, the server deletes the subtree
itself:

```mermaid
sequenceDiagram
    autonumber
    participant W as run process
    participant S as server
    participant E as record

    W->>S: transfer resource → stand, lifetime 24h
    S->>E: owner: run → stand, keep-until = now+24h
    Note over E: the run ends — the resource stays
    loop server sweep
        S->>E: keep-until passed?
    end
    S->>E: delete (cascade, deepest first)
```

Without a lifetime, a transferred resource lives until an explicit
delete.

Stand commands `accept`, `extend`, and `release` return `{"count": N}`,
the number of held roots after the command. Read `state.holdings` through
`graphenectl get stand/<pipeline>` for the full list and deadlines.
Command responses stay small because the entity carries its last 100
responses across Continue-as-New. Holdings and retention are unchanged;
the full stand state is still subject to Temporal workflow payload limits.
