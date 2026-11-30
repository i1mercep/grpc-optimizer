# grpc-optimizer

Solve continuous linear programs (LPs) and convex quadratic programs (QPs) over
gRPC. The Rust server runs [HiGHS](https://highs.dev); your application needs
only a gRPC client. The Python SDK accepts [Pyomo](https://www.pyomo.org)
models and writes feasible solutions back into them.

[Quick start](#quick-start) · [Python example](#solve-from-python) ·
[Architecture](#architecture) · [RPCs](#choose-an-rpc) · [Guides](#guides-and-development)

## Quick start

### With Docker

From a checkout, start the server and solve the bundled production model.
The image includes the client, so you need neither Python nor Rust:

```sh
docker compose up -d --wait
docker compose exec optimizer /app/grpc-optimizer-client --model production --jobs 1
```

In the JSON result, look for `solution.variable_values` of `[60.0, 40.0]` and
`solution.objective` of `3600.0`. The server is also reachable from the host at
`127.0.0.1:50051`. Leave it running for the Python example; when finished, run
`docker compose down`.

Without a checkout, run the published image directly (`amd64` or `arm64`):

```sh
docker run -d --rm --name grpc-optimizer -p 127.0.0.1:50051:50051 \
  ghcr.io/i1mercep/grpc-optimizer:latest
```

Stop it with `docker stop grpc-optimizer`. Pin a release tag in production.

### From source

Install `just`, Rust 1.100+, a C++17 compiler, CMake, libclang, and `protoc`.
HiGHS builds from bundled sources. On Debian/Ubuntu, the native prerequisites
are `build-essential cmake libclang-dev protobuf-compiler`.

```sh
just run               # starts the server on 127.0.0.1:50051
just client --health   # in another terminal; expected: SERVING
```

## Solve from Python

In the checkout, run `just python-setup` (requires [uv](https://docs.astral.sh/uv/))
and use `uv run python` for the example below. In your own Python 3.14 project,
use `uv add /path/to/grpc-optimizer` instead. The SDK includes the gRPC bindings.

The production model earns 40 per unit of `x` and 30 per unit of `y`. It has
100 machine-hours and 160 kg of material. Which mix maximizes profit?

```python
import pyomo.environ as pyo
from grpc_optimizer import solve

m = pyo.ConcreteModel()
m.x = pyo.Var(domain=pyo.NonNegativeReals)
m.y = pyo.Var(domain=pyo.NonNegativeReals)
m.profit = pyo.Objective(expr=40 * m.x + 30 * m.y, sense=pyo.maximize)
m.machine = pyo.Constraint(expr=m.x + m.y <= 100)
m.material = pyo.Constraint(expr=2 * m.x + m.y <= 160)

result = solve(m)
if result.is_optimal:
    print(pyo.value(m.x), pyo.value(m.y), result.objective)  # 60.0 40.0 3600.0
else:
    print(result.status.name)
```

![Production LP: the feasible region lies below both resource limits. The maximum profit of 3600 occurs at their intersection, x = 60 and y = 40.](docs/figures/production.svg)

At `(60, 40)` both resources are fully used: `60 + 40 = 100` machine-hours
and `2 × 60 + 40 = 160` kg. Compare the [wire-format fixture](examples/models/production.json)
with the [Pyomo example](clients/python/pyomo_client.py), or run the convex QP
variant with `just python-pyomo-client --quadratic`.

- **Model support:** continuous variables, one objective, and linear constraints.
  Quadratic objectives must be convex for minimization or concave for
  maximization. Integer variables and quadratic constraints are not supported.
- **Result handling:** `is_optimal` means the optimum was proven. A time-limited
  solve can still return a feasible solution. Without one, `objective` is `None`
  and existing Pyomo values are unchanged.
- **Connection:** pass `endpoint="host:port"` or set `OPT_GRPC_TARGET`; the
  default is `127.0.0.1:50051`. `timeout` limits the whole call; `time_limit`
  limits solver time.

## Architecture

```mermaid
flowchart LR
    accTitle: How a solve reaches HiGHS
    accDescr: Pyomo and other gRPC clients share the same Rust service. Admitted jobs run on blocking workers.
    py["Pyomo via Python SDK"] -->|gRPC| rpc
    stub["Other protobuf clients"] -->|gRPC| rpc
    subgraph replica["One Rust server replica"]
        rpc["Tonic RPC handlers"] --> engine["RPC and solve admission"]
        engine --> worker["Blocking worker: validate and solve with HiGHS"]
    end
```

Tokio handles network I/O; native solves run on blocking workers. Each replica
limits active RPCs and simultaneous solves. When solve capacity is full, the
server rejects the job rather than building an unbounded queue. There is no
database: a session's model lives on one replica for the duration of its RPC.

### Choose an RPC

| Workload | RPC | What crosses the wire |
| --- | --- | --- |
| One model, one answer | `Solve` | One complete model and one result. `solve()` uses this path; `PyomoClient` reuses a channel across calls. |
| Many independent models on one call | `SolveStream` | One complete model per job; results or job errors arrive in completion order. Match them by `request_id`. |
| Same structure, different costs or bounds | `SolveSession` | Send the base model once, then one input per job. Use `GrpcOptimizer` or `AsyncGrpcOptimizer` from Pyomo. |

For example, the production model can answer two capacity scenarios on one
session. Each input overrides the **base model**, not the previous job:

```mermaid
sequenceDiagram
    accTitle: Two production scenarios in one session
    accDescr: The client sends the model once. Job A lowers machine capacity. Job B uses the original capacity without resending the model.
    participant C as Client
    participant S as Optimizer
    C->>S: Open SolveSession with production model
    C->>S: Job A, machine-hours capped at 90
    S-->>C: A optimal, x = 70, y = 20, profit = 3400
    C->>S: Job B, no overrides
    S-->>C: B optimal, x = 60, y = 40, profit = 3600
```

Linear objective coefficients, variable bounds, and constraint bounds can vary
per job. To change constraint coefficients or quadratic terms, open a new
session. See the [Python re-solve example](docs/python.md#re-solve-one-model-grpcoptimizer)
and [session protocol](docs/api.md#stream-inputs-for-one-model).

## Guides and development

Local defaults are loopback, plaintext gRPC, and no authentication. Before
exposing the service, terminate TLS at a gRPC-capable ingress, restrict direct
access to the listener, and enable [OIDC authentication](docs/authentication.md).

| Guide | What it covers |
| --- | --- |
| [Python SDK](docs/python.md) | Async clients, repeated solves, diagnostics, TLS, and building a wheel |
| [API guide](docs/api.md) and [protobuf contract](proto/optimization/v1/optimizer.proto) | Wire messages, result status, per-job errors, and deadlines |
| [Operations](docs/operations.md) | CPU and size limits, deployment, shutdown, and benchmarking; copy [.env.example](.env.example) to configure [Compose](compose.yaml) or `just` |
| [Authentication](docs/authentication.md) | Configure an OIDC issuer and audience; connect with a Zitadel or Keycloak access token |

Run `just` to list recipes. Use `just check` for Rust lint and tests,
`just python-check` for Python formatting, lint, types, and tests, and
`just python-integration` with a running server to check interoperability.

Maintainers: [publish the server image and Python SDK from one GitHub Release](docs/operations.md#releasing).
