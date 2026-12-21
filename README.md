# Unitary node agent

[![Unitary on HEY Research Lab](https://heyresearch.xyz/api/badge/unitary)](https://heyresearch.xyz/project/unitary?utm_source=badge&utm_medium=readme)

Runs on a GPU machine and connects it to **Unitary**, so other people can rent it and the owner earns for every minute it is used.

The agent is one small TypeScript file with no runtime dependencies. It does three things:

1. **Heartbeat.** Every 30 seconds it reports the GPU model, the VRAM and that the machine is online.
2. **Benchmark.** On first start, and whenever the platform asks for a spot check, it measures FP16 matmul throughput inside a CUDA container.
3. **Jobs.** It pulls rental assignments, runs each one in its own Docker container, and reports back how to reach it.

> **Status:** early. The agent has been tested in dry-run mode. Community GPUs are not yet enabled on mainnet.

## Requirements

- Linux with an NVIDIA GPU and working drivers (`nvidia-smi`)
- Docker with the NVIDIA Container Toolkit
- A public IP or hostname that renters can reach
- A node token (`utn_...`) from the **Earn** tab in the Unitary app

## Run

Build the image:

```bash
docker build -t unitary/node-agent .
```

Start it:

```bash
docker run -d --restart unless-stopped --gpus all \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -e UNITARY_API=https://api.unitary.cloud \
  -e NODE_TOKEN=utn_... \
  -e PUBLIC_HOST=$(curl -s ifconfig.me) \
  unitary/node-agent
```

The agent talks to the host's Docker daemon through the mounted socket, and starts rented jobs as sibling containers.

Without Docker for the agent itself (Node 24 or newer):

```bash
UNITARY_API=https://api.unitary.cloud NODE_TOKEN=utn_... PUBLIC_HOST=203.0.113.7 node src/agent.ts
```

## Configuration

| Variable | Required | Meaning |
|---|---|---|
| `UNITARY_API` | yes | Unitary API URL. |
| `NODE_TOKEN` | yes | Node token from the app. Starts with `utn_`. |
| `PUBLIC_HOST` | yes | Public IP or hostname that renters connect to. |
| `DOCKER_RUNTIME` | no | Container runtime for jobs, for example `runsc` (gVisor) for stronger isolation. |
| `BENCH_IMAGE` | no | CUDA image used for the benchmark. Default: `pytorch/pytorch:2.4.0-cuda12.4-cudnn9-runtime`. |
| `DRY_RUN` | no | `1` simulates the GPU and Docker, to try the agent on a machine without a GPU. |

## From listing to payout

1. Register the machine in the app. This creates a node onchain, owned by your wallet.
2. Start the agent with the token the app gives you.
3. The agent runs the benchmark. If the score fits the GPU model, the node goes live and shows up in the rent list.
4. Renters pay per minute. Your share accrues onchain and you claim it in the app.

A node that stops sending heartbeats is hidden from the rent list. Idle nodes get random benchmark spot checks. A node that keeps failing them is paused.

## How jobs are isolated

Each job runs in its own container with:

- `--security-opt no-new-privileges`
- `--pids-limit 4096`
- `--restart no`
- a random host port for every exposed port
- an optional sandboxed runtime through `DOCKER_RUNTIME`

When a job is stopped, its container is removed. On `SIGTERM` the agent stops every running job before it exits. If a container dies on its own, the agent reports it and billing stops there.

The agent needs access to the Docker socket, which is root-equivalent on the host. Run it on a machine dedicated to this purpose.

## Try it without a GPU

```bash
UNITARY_API=https://api.unitary.cloud NODE_TOKEN=utn_... DRY_RUN=1 node src/agent.ts
```

Logs are one JSON object per line.

## Develop

```bash
npm install
npm run typecheck
```

## License

Proprietary, all rights reserved. See [LICENSE](LICENSE).
