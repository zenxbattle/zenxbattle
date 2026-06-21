# ZenXBattle

Competitive coding battle platform — real-time multiplayer code challenges with sandboxed execution. Think LeetCode meets Kahoot, running on Firecracker microVMs.

## How It Works

```
1. Create/join a battle room (real-time, WebSocket)
2. All players see the same coding problem
3. Write code in the browser editor (Python, JS, C++, Go, 50+ more)
4. Submit → Firecracker microVM spins up in ~40ms → executes → judges
5. Leaderboard updates live via Redis sorted sets
6. Winner declared — rankings update atomically
```

## Architecture

```
                    ┌──────────────────┐
   Browser    ─────▶│   ApiGateway     │──── REST (Gin)
   (React)          │   :8080          │
                    └───┬────┬────┬────┘
                        │    │    │
              ┌─────────┘    │    └─────────┐
              ▼              ▼              ▼
        AuthUserService  ProblemService  ChallengeService
        (:50051 gRPC)   (:50053 gRPC)   (:50052 gRPC+WS)
              │              │              │
              │              │   ┌──────────┘
              │              │   │
              ▼              ▼   ▼
        PostgreSQL     MongoDB  Redis
                                 │
                                 ▼
                         CodeExecutionEngine
                         (Docker / Firecracker)
                                 │
                          ┌──────┴──────┐
                          ▼              ▼
                      Docker        Firecracker
                      container     microVM (KVM)
                      (~350ms)      (~40ms snapshot)
```

## Repos (Microservices)

| Service | Repo | Tech |
|---------|------|------|
| **API Gateway** | [ApiGateway](https://github.com/zenxbattle/ApiGateway) | Go, Gin, gRPC clients |
| **Auth Service** | [AuthUserAdminService](https://github.com/zenxbattle/AuthUserAdminService) | Go, gRPC, PostgreSQL, JWT |
| **Problem Service** | [ProblemService](https://github.com/zenxbattle/ProblemService) | Go, gRPC, MongoDB, NATS |
| **Challenge Service** | [ChallengeService](https://github.com/zenxbattle/ChallengeService) | Go, gRPC, WebSocket, PostgreSQL |
| **Code Engine** | [CodeExecutionEngine](https://github.com/zenxbattle/CodeExecutionEngine) | Go, Docker, Firecracker, NATS |
| **Frontend** | [Frontend](https://github.com/zenxbattle/Frontend) | React, Vite, TypeScript, shadcn/ui |
| **RedisBoard** | [RedisBoard](https://github.com/zenxbattle/RedisBoard) | Go, Redis ZSET |
| **Monitoring** | [MonitoringService](https://github.com/zenxbattle/MonitoringService) | Prometheus, Grafana |
| **Shared Proto** | [CommonProto](https://github.com/zenxbattle/CommonProto) | Protocol Buffers, gRPC |
| **Infrastructure** | [infrastructure](https://github.com/zenxbattle/infrastructure) | Terraform, K3s, ArgoCD |

## Quick Start (Local)

```bash
# Clone all repos
for repo in ApiGateway AuthUserAdminService ProblemService ChallengeService \
            CodeExecutionEngine Frontend CommonProto infrastructure \
            MonitoringService RedisBoard; do
  git clone https://github.com/zenxbattle/${repo}
done

# Start infrastructure
docker-compose -f infrastructure/docker-compose.yml up -d
# → PostgreSQL, Redis, MongoDB, NATS

# Start services (each in its directory)
cd AuthUserAdminService && go run cmd/main.go &
cd ProblemService && go run cmd/main.go &
cd ChallengeService && go run cmd/main.go &
cd CodeExecutionEngine && go run cmd/main.go &
cd ApiGateway && go run cmd/main.go &
cd Frontend && bun run dev &

# → http://localhost:5173
```

## Production (K3s)

```bash
# One-command deploy on a K3s cluster
kubectl apply -k https://github.com/zenxbattle/infrastructure/tree/k3s/k3s

# Check status
kubectl get pods -n zenxbattle
# → 12/12 pods running
```

## Code Execution: Docker vs Firecracker

| Metric | Docker | Firecracker Snapshot |
|--------|--------|---------------------|
| Latency (Python) | 350ms | **40ms** (8.7x faster) |
| Latency (JS) | 565ms | **19ms** (29.7x faster) |
| Isolation | Process namespaces | **Hardware KVM VM** |
| Memory/request | ~15MB | 512MB |
| Kernel | Shared host | **Dedicated** |
| Multi-tenant safe | No | **Yes** (Lambda-grade) |

Full benchmark case study: [CodeExecutionEngine/README.md](https://github.com/zenxbattle/CodeExecutionEngine)

## Server Details

- **Host:** MSI Modern 14 B5M (AMD Ryzen 7 5700U, 16GB, Fedora 40)
- **Domain:** ssh.lijuu.me (Cloudflare Tunnel)
- **K3s:** v1.35.5+k3s1, single-node (xcode.local)
- **Firecracker:** v1.16.0, KVM enabled, `/dev/vhost-vsock` available

## License

MIT
