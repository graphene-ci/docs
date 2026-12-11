---
sidebar_position: 1
title: Execution model
sidebar_label: Execution model
---

# Execution model

## One binary

A pipeline compiles into one binary. That binary executes in two
roles; the code is the same, the launch environment assigns the role:

| Role | Where it runs | What it does |
|---|---|---|
| `run` | the run's process: a container launched by the server, or a process launched by the user | drives the run |
| `machine` | a container on an agent's machine | executes the actions addressed to that machine |

There is no third form: everything the user writes executes in one of
these two instances of the same binary.

## Who connects to whom

There are exactly three kinds of connections in the system, all
leading to the server — outbound. The internal infrastructure —
Temporal (the durable core), the image registry, the blob store — is
invisible and unaddressable from outside:

```mermaid
flowchart LR
  subgraph OUTSIDE["outside"]
    RW["run process<br/>(role: run)"]
    B["browser / graphenectl"]
    subgraph M["user machine"]
      A["agent"]
      MC["container<br/>(role: machine)"]
    end
  end
  subgraph SRV["server — one port"]
    S["graphene server"]
  end
  subgraph INSIDE["internal infrastructure: unaddressable from outside"]
    T[("Temporal")]
    R[("image registry")]
    BL[("blob store")]
  end
  RW -->|"gRPC"| S
  MC -->|"gRPC"| S
  A -->|"outbound gRPC<br/>no ports on the machine"| S
  B -->|"HTTP / JSON"| S
  S --> T
  S --> R
  S --> BL
```

The pipeline, the agent, and the browser know one address: the
server's port.

## The run

A run starts through the server. The identifier names exactly one
logical execution, in every state. The same request under the same id
— the pipeline and the params — answers `exists` and returns that run,
open or closed, however it closed: a client whose answer was lost asks
again and nothing starts twice. Another request under a taken id is a
conflict (`ALREADY_EXISTS`), never a second execution; a re-run is a
new id. The horizon of this promise is the namespace's retention of
executions: after it, an id is a new name. Absent is said only when
the service says so — a server that could not ask Temporal answers
`UNAVAILABLE`, not `NOT_FOUND`.

Under the pipeline's `queue` policy a firing that arrives while a run
is live is `queued`: it has its run id at once and starts when the live
run ends. The queue holds one firing — cron does not pile up behind a
long run — and a newer firing displaces the older one, which is named
in the answer and never runs.

There are two ways to give a run its executor:

- **Managed** — an image is given at start: the server launches the
  container itself and removes it after completion.
- **Inplace** — the user launches the binary themselves, anywhere:
  local development, their own orchestrator. The server only starts
  the run's process.

```mermaid
sequenceDiagram
    autonumber
    participant U as graphenectl / browser
    participant S as server
    participant T as Temporal
    participant W as run process (run)

    U->>S: start run (id, pipeline, params[, image])
    S->>T: start the run's process<br/>(id exists — attach, not a second run)
    alt managed: image given
        S->>W: launches a container from the image
    else inplace
        Note over W: the user launched the binary themselves
    end
    W->>S: connects (run token)
    S->>T: proxies: the executor receives work
    W->>W: recording pass, then execution
    W-->>S: run result
    alt managed
        S->>W: removes the container
    end
```

A run is recoverable: the execution history lives in Temporal, not in
the process. A crash, a restart, a network drop lose nothing — when
the executor comes back, the run continues from where it stopped.
Successfully completed actions never execute twice.

## Actions on a machine

An action is always addressed to an agent and executes on its
machine — not in the run's process. One container per (agent × run)
pair, brought up by the first action:

```mermaid
sequenceDiagram
    autonumber
    participant W as run process (run)
    participant S as server
    participant A as agent
    participant C as container (machine)

    W->>S: action → agent X
    alt first action of this (agent × run) pair
        S->>A: bring up a container from the run's image
        A->>S: pulls the image (through the registry behind the server)
        A->>C: starts it, role machine
        C->>S: connects (run token)
        S-->>S: waits until the container accepts work
    end
    S->>C: action
    C->>C: executes the function
    C-->>S: result
    S-->>W: result
    Note over W,C: subsequent actions go straight to the same container
    W-->>S: run closed
    S->>A: take the container down
    A->>C: stops it
```

The agent is a host, not an executor: it brings the container up and
watches it, but never looks inside the actions.

The server's call that brings the container up precedes the FIRST call of
a run on a machine only; the calls after it go straight to the machine,
and each costs about half the run's history it cost when every call was
preceded by it. Should the machine's container go away between two calls —
the machine rebooted, the container was lost — the next call is not started
within a minute: it is then made again behind a fresh call that brings the
container up. That call never ran, so nothing runs twice.

## The recording pass

Before the run starts, the pipeline function executes once in
recording mode:

- nothing executes — declarations of actions and resources only get
  registered;
- reads from resources return optimistic zeros (booleans — `true`),
  so guard conditions do not cut the walk short;
- everything found — actions, resource kinds — is known to the
  executor before work begins.

This is why actions and resources are declared right where they are
used, with no separate registration. The price: pipeline code must
survive a pass with zero-valued data.

## Run completion

Success, failure, and cancellation end down the same road:

```mermaid
flowchart TD
    E["run ends:<br/>success / failure / cancellation"] --> O["resources the run still owns:<br/>cascade delete, deepest first"]
    E --> Tr["transferred resources:<br/>untouched"]
    Tr --> TTL["transferred with a lifetime:<br/>the server deletes them when it expires"]
    E --> C["containers: the managed executor<br/>and the machine containers come down"]
```

## The run's history is a budget

A run is one workflow, and it has no continuation: the function a run
executes is an ordinary program with live state, which cannot be carried
into a new history. Temporal ends a workflow at its history limit — 51,200
events or 50 MB — and a run ended that way runs none of its teardown.

History grows with what the workflow does, not with time:

- an activity call, a timer, a signal into the run and each domain event
  it emits cost events of the run's own history;
- waiting in a loop — a timer and an activity every few seconds — spends
  about 17,000 events an hour. That is three hours of life.

So a long run waits inside an activity, not in the workflow. An activity
that polls and heartbeats writes nothing to the history while nothing
changes, and its heartbeat details carry the progress. A signal or a domain
event in the run's history marks a decision that changed — a step started,
failed, completed — never progress.

A run killed without its teardown — the history limit is one way — has its
leftovers taken down by the server: it finds the records of a run that is
over and tears them down, as the run itself would have.
