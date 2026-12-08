# Sarafadeen Ibrahim Ayomide

**DevRel Engineer · Solutions / Forward Deployed Engineer · Technical Content Engineer**
Remote (EMEA / UTC+1) · [LinkedIn](https://www.linkedin.com/in/sarafadeen-ibrahim) · `sarafadeenibrahim70@gmail.com`

I build reproducible developer labs, OpenTelemetry debugging walkthroughs, and code-backed technical content across observability, cloud infrastructure, and AI developer tools.

---

### Featured open-source project: [`formatio-failure-lab`](https://github.com/ibrahim-enejy/formatio-failure-lab)

A 4-runtime chaos and evaluation monorepo (`Node.js` / `Express`, `Go` / `Gin`, `Python` / `FastAPI`, `Next.js 15`) with **18 executable production failure scenarios**—each pairing a deterministic `trigger.sh`, reproduction steps, and a `git apply`-verified `solution.patch`—plus a 5-minute `--golden-loop` script:

- Heap OOM kills (`SIGKILL 137`) & 15s upstream connection starvation
- Detached Node.js unhandled promise rejections dropping OTLP spans on exit
- 3-service W3C `traceparent` distributed origin cascades (`Node -> Go -> Python`)
- Go goroutine leaks, FastAPI `async def` CPU starvation & PostgreSQL pool lockups
- BuildKit secret mounts, live runtime CVE prioritization & `/mcp` secret-redaction boundaries

### Live debugging walkthrough (Scenario 17)

[![Scenario 17 distributed-tracing walkthrough](https://img.youtube.com/vi/1uRGQaZ3ZwY/hqdefault.jpg)](https://youtu.be/1uRGQaZ3ZwY)

Tracing a 3-service `Node -> Go -> Python` failure cascade via W3C `traceparent` to isolate the true origin span from misleading container CPU and gateway 502 logs ([watch on YouTube](https://youtu.be/1uRGQaZ3ZwY)).

---

### Selected engineering writing

| Topic | Publication | Link |
| :--- | :--- | :--- |
| Connecting coding agents to redacted traces via 29 `/mcp` tools | Formatio | [Coding agents in production via `/mcp`](https://formatio.cloud/blog/coding-agents-in-production-mcp) |
| Tracing a 3-service `Node -> Go -> Python` outage to its origin span | Formatio | [Why pod CPU and 502 logs lie](https://formatio.cloud/blog/why-pod-cpu-and-502-logs-lie-distributed-origin) |
| Lightweight OpenTelemetry via Railpack vs. collector sidecars | Formatio | [Railpack OTel vs. sidecars](https://formatio.cloud/blog/zero-code-railpack-otel-vs-sidecars) |
| Multi-runtime IDP migration & flat-pricing economics | Formatio | [Moving from Qovery to Formatio](https://formatio.cloud/blog/moving-from-qovery-to-formatio-flat-pricing) |
| Infrastructure & protocol adoption analysis | *The New Stack* | [Why is IPv6 adoption slow?](https://thenewstack.io/why-is-ipv6-adoption-slow/) |
| Multi-node GPU cluster networking for distributed training | Nebius | [Cluster networking for AI training & inference](https://nebius.com/blog/posts/cluster-networking-for-ai-training-inference) |
| Kernel-level observability for Kubernetes & Linux | Middleware.io | [eBPF observability](https://middleware.io/blog/ebpf-observability/) |
| Edge routing & global DNS architecture | Gcore | [Implementing GeoDNS](https://gcore.com/blog/implementing-geodns/) |

---

### Stack, certifications & community

- **Languages & runtimes:** Python (`FastAPI`, CLI/CI automation), TypeScript/JavaScript (`Node.js`, `Express`, `Next.js 15`), Go (`Gin`, handler/unit-test verification), SQL / SQLite, PostHog HogQL, Bash
- **Observability & infrastructure:** OpenTelemetry (OTLP, W3C `traceparent`), eBPF concepts, Model Context Protocol (`/mcp`), Docker Swarm, Kubernetes, AWS ECS, Google Cloud Run, OCI, Railpack, BuildKit
- **Certifications:** Oracle Cloud Infrastructure (OCI) Multicloud Architect Professional (2025) · PreSales Academy (PSA) Certified Solutions Consultant (2026)
- **Community:** President & Lead, Google Developer Students Club (GDSC) · Co-host, regional Google Developer Group (GDG) DevFests & multi-track hackathons
