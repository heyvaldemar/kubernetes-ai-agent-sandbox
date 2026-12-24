# 3. Egress as an allowlist, and a second wall at the destination

- Status: accepted
- Date: 2026-10-13

## Context

What a fooled agent does next is mostly a network question: send the task to an outside address, ask the metadata service for credentials, call another team's service, talk to the Kubernetes API. Each of those is a connection the agent did not need to make.

## Decision

The `agents` namespace denies all ingress and egress by default (`network-policies.yaml`). Two egress rules open what an agent needs: DNS to the cluster's DNS service, and TCP 9898 to the tool gateway in `tools`. The tool gateway accepts calls only from sandbox namespaces. A second wall stands at the destination: `corp` refuses every namespace labelled as a sandbox, so a mistake in the sandbox's own policies does not open it.

## Consequences

- The agent reaches its tool and nothing else, and the e2e run proves both halves: the demo agent is blocked, and a pod outside the sandbox reaches the same addresses.
- With the sandbox's egress opened on purpose, the e2e run shows the internet answering and `corp` still refusing. The first wall is what keeps the internet out; the second is what keeps other teams' services out when the first is wrong.
- DNS stays open, and DNS can carry data. Closing it needs a resolver that answers only allowed names.
- Every new tool is a policy change, reviewed as one.

## Alternatives

- **An egress gateway or a forward proxy with an allowlist of names.** Allows `api.example.com` by name and logs every call; one more component on the path of every request.
- **FQDN-aware network policies (Cilium).** Names instead of IP ranges in the policy itself; ties the sandbox to one network plugin.
- **A service mesh with mTLS and authorization policies.** Identity-based rules between services; far more than an agent sandbox needs to start with.

## Revisited, 2026-10-14

The one destination is now the MCP server ([ADR 5](0005-an-mcp-server-as-the-only-door.md)), on TCP 8080 in `mcp`. The tool gateway takes calls only from the MCP server, and the records service behind the records tool sits in `corp`, behind the second wall. With the sandbox's egress opened on purpose, the e2e run shows `corp`, the records service and the report service all still refusing it.

## Revisited, 2026-10-20

DNS was the first wall's one opening: the agents asked the cluster's CoreDNS, which forwards to the internet, and a name looked up can carry data out (the threat model listed it as a residual risk). The agents now have a resolver of their own (`manifests/agent-dns.yaml`): CoreDNS with the `kubernetes` plugin and no `forward` block, which answers for `cluster.local` and nothing else. Their network policy allows DNS to it alone, so a pod that ignores its `dnsConfig` and asks the cluster's CoreDNS gets nothing. The rest of the cluster keeps the forwarding CoreDNS, which the e2e's outside-the-sandbox controls need. The e2e proves both halves in step 6: from a sandbox pod, the MCP server's name resolves and example.com does not, and the cluster's CoreDNS does not answer; from outside the sandbox, example.com resolves. The step was run against the sandbox as it was before the change and failed there, on both sandbox lookups (run [39441398734](https://github.com/heyvaldemar/kubernetes-ai-agent-sandbox/actions/runs/39441398734)).

Building it found a second thing. A sandbox pod that asked the cluster's CoreDNS at its very first instant sometimes got an answer (run [39445988635](https://github.com/heyvaldemar/kubernetes-ai-agent-sandbox/actions/runs/39445988635)): kind's network plugin, kindnet, judges a pod's packets only once the pod's address is in its rules, a moment after the pod starts. The agents' Jobs now wait at a gate, an init container that lets the agent start only once the agents' resolver answers and the cluster's CoreDNS does not. The e2e measures the first instant on every run and gates the rest: with the gate, step 6's lookups and step 7's re-closed wall hold.

## Revisited, 2026-11-15

The first instant was measured outside this repository, on fresh kind clusters that hold nothing but a policy refusing all egress and pods that send from their first millisecond ([netpol-first-instant](https://github.com/heyvaldemar/netpol-first-instant), run [43749621483](https://github.com/heyvaldemar/netpol-first-instant/actions/runs/43749621483), 20 clusters per network plugin, 10 pods each). On kindnet every pod got out: 200 of 200 on runc and 200 of 200 on gVisor. Each got out for up to about a second, 1,000 ms at most on runc and 1,090 ms on gVisor. A connection opened in that second still answered twelve seconds later, because kindnet judges a connection once, at its first packet. Calico v3.33.0 and Cilium 1.20.4 held from the first millisecond, with 0 of 200 each. Pods behind a gate like the agents' got nothing on any of the four plugins (0 of 100 each).

The cause is in kube-network-policies, which kindnet runs inside it. It holds back for judgement only the packets of pods whose address it has already read from the API server, and it rewrites its rules at most once a second. The kubelet reports a new pod's address while the pod's containers may already be running. Each window closed within 22 ms of kindnet's first rewrite after the pod's address appeared. The Kubernetes documentation asks for the opposite: filtering in force from the very first instant a container starts. The finding is reported upstream as [kubernetes-sigs/kube-network-policies#452](https://github.com/kubernetes-sigs/kube-network-policies/issues/452). It is fixed in [v1.2.0](https://github.com/kubernetes-sigs/kube-network-policies/releases/tag/v1.2.0), released on 23 December 2026. A program that embeds the library, as kindnet does, has to turn the fix on itself, and kind's main had not on that day: with v1.2.0 as merged there, 200 of 200 pods still got out, and with the fix turned on, 0 of 200 (run [51454826400](https://github.com/heyvaldemar/netpol-first-instant/actions/runs/51454826400), runc, 20 clusters each). No kind release carries it yet, so the gate stays.

Until now the gate was relied on and the first instant only measured. The e2e now checks it. Step 6 starts a pod made from the agents' own Job, gate included, whose command asks from its first instant: the internet by address over TCP and over DNS, the cluster's CoreDNS, and the API server at `KUBERNETES_SERVICE_HOST:443`, which the pod's policy refuses and which is always up. It must get nothing, and the MCP server must answer its first try. With the gate it got nothing (run [43750978949](https://github.com/heyvaldemar/kubernetes-ai-agent-sandbox/actions/runs/43750978949)). With the gate removed, the same pod got answers from the internet and the CoreDNS (run [43753605593](https://github.com/heyvaldemar/kubernetes-ai-agent-sandbox/actions/runs/43753605593)), though not in every run: in [43750981541](https://github.com/heyvaldemar/kubernetes-ai-agent-sandbox/actions/runs/43750981541) its container started after kindnet had already learned its address. The API server was added to the questions on 2026-12-01. With the gate removed, four of five runs failed with answers from the API server, the CoreDNS and the internet (for example run [46706768728](https://github.com/heyvaldemar/kubernetes-ai-agent-sandbox/actions/runs/46706768728)), and one passed ([46706764557](https://github.com/heyvaldemar/kubernetes-ai-agent-sandbox/actions/runs/46706764557)), so one green run does not show that the gate is there: the check catches its removal in most runs, not in every one. The gate lives in the agents' Jobs, not in admission, so a workload written without it still gets that second.

## How to explain this to a customer

An agent can talk to the one tool it was given and nothing else: not the internet, not the cloud's credential service, not other teams' systems, not the cluster's control plane. The systems it must never reach also refuse it themselves, so a single mistake in the agent's own rules does not open them.
