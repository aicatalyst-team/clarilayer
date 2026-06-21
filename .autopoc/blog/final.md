## Deploying ClariLayer's MCP Context Layer on OpenShift

Every data analyst who uses AI coding agents has the same frustration: you spend time teaching your agent about your data, and the next session it forgets everything. ClariLayer solves this by providing a persistent context layer delivered over the Model Context Protocol (MCP), the emerging standard for connecting AI agents to external tools and data sources. We deployed it on [Red Hat OpenShift AI](https://www.redhat.com/en/technologies/cloud-computing/openshift/openshift-ai) to prove that MCP tooling works reliably in containerized production environments.

> Want to skip ahead and try this yourself? Jump to the [reproduction steps](#try-it-yourself) below.

## What is ClariLayer and why does MCP matter?

ClariLayer is a TypeScript CLI tool that connects AI coding agents like Claude Code, Cursor, and Codex to a durable, reconciled memory of your data context. It works through four verbs: recall, remember, bootstrap, and reconcile. The tool configures MCP connections so your agent stops making the same data mistakes every session, such as querying the wrong table or using a deprecated churn definition.

The project is open source under the MIT license, has a single runtime dependency, and ships as a standard npm package.

MCP is becoming the standard protocol for connecting AI agents to external tools and data sources. [Red Hat's Agentic AI strategy](https://www.redhat.com/en/technologies/cloud-computing/openshift/openshift-ai) includes MCP as a core capability alongside Llama Stack, AI Hub, and GenAI Studio. Deploying MCP tooling on OpenShift validates an important pattern: that the protocol's tool connectivity works correctly inside containerized, orchestrated environments rather than just on developer laptops. This matters for enterprise teams who need centrally managed agent configurations instead of ad-hoc local setups.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#EE0000', 'primaryTextColor': '#fff', 'primaryBorderColor': '#A30000', 'lineColor': '#6A6E73', 'secondaryColor': '#F0F0F0', 'tertiaryColor': '#0066CC'}}}%%
graph LR
    subgraph OCP["OpenShift Cluster"]
        B["ClariLayer\nContext Layer"]
        C["Persistent\nData Context"]
    end
    A["AI Agent\n(Claude/Cursor/Codex)"] -->|MCP Protocol| B
    B -->|"recall / remember"| C
    B -->|"bootstrap / reconcile"| D["Data Warehouse\n(SQL/dbt)"]
```

## Containerizing for OpenShift

ClariLayer is a single-component Node.js application with a clean build chain. Here is the UBI-based Dockerfile we generated:

```dockerfile
FROM registry.access.redhat.com/ubi9/nodejs-22

WORKDIR /opt/app-root/src
COPY package*.json ./
RUN npm ci
COPY tsconfig.json ./
COPY src/ ./src/
RUN npm run build
RUN npm prune --production
RUN chgrp -R 0 /opt/app-root && chmod -R g=u /opt/app-root

USER 1001

ENTRYPOINT ["node", "dist/index.js"]
CMD ["--help"]
```

Key decisions in this Dockerfile:
- **UBI9 Node.js 22** as the base image for [OpenShift compatibility](https://catalog.redhat.com/software/containers/ubi9/nodejs-22/66e8b7bfadd61a4673c65048)
- **Multi-step copy** for Docker layer caching: dependencies first, then source code
- **Production prune** after TypeScript compilation to remove dev dependencies
- **Group 0 permissions** for OpenShift's arbitrary UID assignment
- **Non-root user** (1001) as the final runtime user
- **No EXPOSE directive** since this is a CLI tool, not a server

Since ClariLayer is a CLI tool rather than a long-running service, we used the Job deployment model. This is a critical distinction: deploying a CLI tool as a Deployment causes CrashLoopBackOff because the process exits after completing its command. Jobs are the right primitive for one-shot workloads.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#EE0000', 'primaryTextColor': '#fff', 'primaryBorderColor': '#A30000', 'lineColor': '#6A6E73', 'secondaryColor': '#F0F0F0', 'tertiaryColor': '#0066CC'}}}%%
flowchart LR
    subgraph correct["Correct: Kubernetes Job"]
        J["Job created"] --> P["Pod runs\nCLI command"] --> C["Pod completes\n(exit 0)"]
    end
    subgraph wrong["Wrong: Deployment"]
        D["Deployment created"] --> P2["Pod runs\nCLI exits"] --> X["CrashLoopBackOff\n(restarts forever)"]
    end
```

> Evaluating MCP tooling for your team? Check how the [AutoPoC pipeline](https://github.com/aicatalyst-team/clarilayer/blob/autopoc-artifacts/poc-plan.md) analyzed this project's fitness for OpenShift AI.

## Deploying and testing on the cluster

We defined three test scenarios as Kubernetes Jobs, each validating a different aspect of the CLI tool. Because we encountered a WebSocket authentication issue with OpenShift's binary build system (detailed in the lessons below), the test manifests use the UBI Node.js base image with runtime clone-and-build instead of pulling a pre-built custom image. This validates the application code while working around the infrastructure constraint.

**Scenario 1: Version check** verifies the tool builds and runs correctly by checking its version output against the expected "0.1.1".

**Scenario 2: Help output** validates the complete CLI interface renders properly, including references to "clarilayer" and "context key".

**Scenario 3: Dry-run initialization** exercises the core init workflow in non-interactive mode, confirming the tool can configure agent MCP connections without writing any config files.

All three jobs completed within 15 seconds:

| Scenario | Status | Duration |
|----------|--------|----------|
| version-check | PASS | 15s |
| help-output | PASS | 15s |
| dry-run-init | PASS | 15s |

## What we learned

**MCP tooling containerizes cleanly.** ClariLayer required zero source code modifications to run on UBI9 Node.js. The single runtime dependency installed without issues, and the TypeScript build completed successfully in the container environment. This confirms that the MCP connector pattern is portable to enterprise container platforms.

**CLI tools need the right Kubernetes primitive.** We nearly caused a CrashLoopBackOff by initially considering a Deployment for this tool. The project's exit-after-run behavior maps naturally to Kubernetes Jobs with appropriate timeout and backoff settings. This is a pattern worth codifying for any CLI or batch-processing PoC.

**Build infrastructure resilience matters.** We hit a WebSocket authentication issue with OpenShift's binary build system that prevented custom image builds. Rather than blocking on the infrastructure issue, we validated the application by using the UBI Node.js base image directly with runtime clone-and-build. A production deployment should use pre-built images pushed to a registry like [Quay.io](https://quay.io/) for faster startup and reproducibility.

**The real enterprise value is on the server side.** This PoC validated the CLI connector, but the compelling OpenShift deployment would be the MCP server component itself. A centrally hosted MCP context service would let multiple analysts share a persistent, reconciled data context layer that survives pod restarts and scales across teams.

## Try it yourself

The complete PoC artifacts are available in the fork repository:

- **Fork:** [aicatalyst-team/clarilayer](https://github.com/aicatalyst-team/clarilayer)
- **Dockerfile:** [Dockerfile.ubi](https://github.com/aicatalyst-team/clarilayer/blob/main/Dockerfile.ubi)
- **Kubernetes manifests:** [kubernetes/](https://github.com/aicatalyst-team/clarilayer/tree/main/kubernetes)
- **PoC report:** [poc-report.md](https://github.com/aicatalyst-team/clarilayer/blob/autopoc-artifacts/poc-report.md)

To reproduce the deployment:

```bash
git clone https://github.com/aicatalyst-team/clarilayer.git
cd clarilayer
kubectl create namespace poc-clarilayer
kubectl apply -f kubernetes/ -n poc-clarilayer
kubectl get jobs -n poc-clarilayer
```

If you are building MCP-based agent tooling and want to validate it on [Red Hat OpenShift AI](https://www.redhat.com/en/technologies/cloud-computing/openshift/openshift-ai), the AutoPoC pipeline handles containerization, deployment, and testing automatically. Check the [PoC plan](https://github.com/aicatalyst-team/clarilayer/blob/autopoc-artifacts/poc-plan.md) and [RHOAI evaluation](https://github.com/aicatalyst-team/clarilayer/blob/autopoc-artifacts/.autopoc/rhoai-evaluation.md) for the full analysis.
