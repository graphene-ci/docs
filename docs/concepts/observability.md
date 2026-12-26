---
sidebar_position: 6
title: Observability
sidebar_label: Observability
---

# Observability

Every record is observed as one subject through five dimensions:

1. **state** — the current spec, lifecycle phase, owner, labels, timestamps,
   and kind-specific state;
2. **events** — the record's durable history, including commands and activity
   transitions;
3. **logs** — structured telemetry attributed to the record;
4. **metrics** — its metric series and samples;
5. **trace** — spans covering the workflow and activities that act for it.

The dimensions belong to the record, not to a particular runner or backend.
The same commands therefore work for a run, agent, artifact, Docker container,
Kubernetes object, source, or system record:

```console
$ graphenectl get docker/pg-exporter
$ graphenectl events docker/pg-exporter
$ graphenectl docker/pg-exporter logs -f
$ graphenectl docker/pg-exporter metrics -f
$ graphenectl docker/pg-exporter trace -f
```

## Attribution

Pipeline and server worker interceptors attach the record reference and its run,
agent, namespace, and contour context to emitted telemetry. Agent observation
beats carry host-command output and resource stats on the machine; a
container's Prometheus endpoint is scraped at its own step, histograms and
summaries included, shipped as read — kind and time preserved, nothing
re-exported after the last reading. A container's log is followed as a stream,
not sampled by the beat, and its last lines and samples are read before it is
removed. This makes library resources observable without each
library inventing a transport.

The labels a machine was declared with ride on everything it ships: a label
`role` is the attribute `graphene.label.role` of the executor's logs, metrics
and spans, of the readings scraped from its containers, of the telemetry its
workloads send, and of the agent's own log. So a dashboard picks machines by
what the pipeline called them, not by their names:

```go
pipeline.NewAgent(ctx, "x-1", pipeline.WithLabels(map[string]string{"role": "db"}))
```

```promql
avg by ("graphene.agent") (rate({"node_cpu_seconds_total", "graphene.label.role"="db"}[1m]))
```

The label belongs to the machine's record: a run that attaches a machine from a
stand sees the labels it was declared with. The executor and the agent take
them when they start and when they connect; a label changed later shows after
that. Labels under `graphene.io/` stay off telemetry, and a `graphene.label.*`
a workload writes itself is dropped.

## One run, one trace

A run is one trace. The span that starts the run workflow is its root, and
everything the run starts continues it: the run's activities, and the records it
declares — agents, containers, volumes, Kubernetes objects — with their own
activities. Before the start each of those records was a trace of its own, tied
to the run by the `graphene.run` attribute only; the attribute still carries the
correlation where a trace cannot.

The run has a span over its whole life, `RunWorkflow:<pipeline>`. A record has
none: it may stay open for weeks and has no end to measure. What it does hangs
directly under the span that started it, however often a worker loads the
record again.

The parent is set at start and never after. A signal or an update that arrives
from elsewhere — `graphenectl`, another record, a timer — opens its span in the
signaler's trace and does not move the running record into it. For the same
reason only starts are traced on the client side: the system polls records with
describe every few seconds, and a span per poll would bury the traces.

Two consequences:

- A child run (`pipeline.Run`, `RunAll`) continues its parent's trace. A run
  started by a schedule does not continue the pipeline record's trace — it is
  detached, or every run of a pipeline would lie in one trace.
- The Go SDK opens no user spans inside workflow code. A stage is what the
  activities of that stage look like: their `StartActivity` spans, or an
  `obs.Span` inside an activity body.

## Telemetry of workload containers

The tool a pipeline runs — a test suite, stroppy, a benchmark — speaks
OpenTelemetry but knows neither the server nor a token. The executor of the
machine role opens a local OTLP intake: one plaintext port on the loopback and
on the docker bridge, taking gRPC and HTTP alike. The docker library puts its
address into every container's `OTEL_EXPORTER_OTLP_ENDPOINT` (a user-set
endpoint wins). The intake overwrites the correlation attributes —
`graphene.namespace`, `graphene.run`, `graphene.agent`, `graphene.role=workload`
— on every resource and forwards to the server under the executor's own
credential, the path the executor's own telemetry takes. A workload cannot
claim another run or namespace: whatever it wrote there is replaced. Its
signals then answer to the run's `ref+query` like the executor's do, and
`graphene.role` tells them apart. The server copies these resource attributes
onto every span that does not carry them itself: a trace is found by span
tags, and a trace backend need not match resource attributes by them
(VictoriaTraces does not under their plain names).

The docker library also puts the W3C context of the activity that starts the
container into its environment: `TRACEPARENT`, `TRACESTATE` and `BAGGAGE` (a
`TRACEPARENT` the spec sets itself wins). For a job the activity span is the
parent — the activity lives as long as the job, and the job's spans nest under
it. For a long-lived container record it is a **link** by convention: the
activity ends when the container has started, so the tool starts its own roots
linked to that start. Whether an SDK reads `TRACEPARENT` from the environment is
that SDK's affair — check the tool. A service kept on a stand and used by
another run is not in that run's trace through start-time context at all; that
takes per-request propagation, which is the tool's side.

## A record's signals are its own

A ref is a name, and names are reused: run after run declares `agent/db-1` or
`docker/pg`. Each declaration is a new record, and the previous bearer of the
name is not its past. Dimensions 3–5 are therefore bounded by the record's
birth — the start of the first run of its workflow chain, so a long-lived
record that has continued-as-new keeps its whole history. Logs, metrics and
traces older than the record are not shown as its own, in `graphenectl`, in
`run watch`, and in Studio alike.

The bound carries a few seconds of slack: a signal's timestamp is set on the
machine that emitted it, the record's birth on the server. When the birth
cannot be established — the first run is past the namespace's retention — no
bound is applied: showing too much is better than hiding a long-lived record's
own history. A run's id is unique, so a run needs no bound.

## History and live follow

Events come from durable workflow history. Logs, metrics, and traces first read
a snapshot from their configured backend and then, with `-f`, continue from the
server's live OTLP fan-out. Slow consumers receive explicit dropped-signal
accounting rather than a silent claim of completeness.

The development stack uses VictoriaLogs, VictoriaMetrics, and VictoriaTraces.
These are adapters behind standard LogsQL, PromQL, Jaeger, and OTLP surfaces;
they are not part of the Graphene record model.

See [`graphenectl` observing](../graphenectl/observe.md) for command forms and
raw backend queries.
