# CI/CD Lab: podinfo on k3s with GitHub Actions

> Fork of [stefanprodan/podinfo](https://github.com/stefanprodan/podinfo) (Apache-2.0), used as the application for this CI/CD lab. The original README is in [UPSTREAM-README.md](UPSTREAM-README.md).

End-to-end CI/CD pipeline that tests, builds and deploys a Go microservice
([podinfo](https://github.com/stefanprodan/podinfo)) to a self-hosted
Kubernetes cluster (k3s) on an Ubuntu Server VM, on every push to `master`.

## Architecture

```mermaid
flowchart LR
    dev[Developer<br/>git push] --> gh[GitHub Actions]

    subgraph ci [CI · GitHub-hosted runners]
        test[test<br/>go test] --> build[build<br/>docker build + push]
    end

    gh --> test
    build --> hub[(Docker Hub<br/>als098/podinfo:sha)]

    subgraph vm [Ubuntu Server VM]
        runner[self-hosted runner<br/>kubectl apply] --> k3s[k3s API]
        k3s --> pods[podinfo pods x2]
    end

    build --> runner
    hub -. image pull .-> pods
    pods --> svc[NodePort :30091]
```

## Pipeline stages

| Job | Runs on | What it does |
|---|---|---|
| `test` | `ubuntu-latest` | Runs `go test ./...`. If tests fail, nothing is built or deployed. |
| `build` | `ubuntu-latest` | Builds the image and pushes two tags: the commit SHA and `latest`. |
| `deploy` | `self-hosted` (VM) | Sets the image tag to the commit SHA, runs `kubectl apply`, waits for the rollout and runs a health check. |

## Design decisions

- **Build on GitHub, deploy on the VM.** GitHub's runners have fast internet, so building and pushing happens there. The VM only pulls the final image, and the k3s API is never exposed to the internet.
- **Immutable image tags.** Each deploy uses `als098/podinfo:<commit-sha>` instead of `latest`. Every commit produces a real change in the Deployment, which triggers a rollout and gives you a rollback history (`kubectl rollout undo`).
- **No `sudo` in CI.** The kubeconfig is stored as a GitHub secret (`KUBE_CONFIG`), written to a temporary file for the job and deleted afterwards.
- **Zero-downtime rolling updates.** A `readinessProbe` (`/readyz`) keeps traffic away from pods until they are ready, and a `livenessProbe` (`/healthz`) restarts a container that stops responding.
- **Resource limits.** CPU and memory requests and limits stop one pod from starving the node.
- **Smoke test.** The pipeline only goes green when `/healthz` answers after the deploy.

## Stack

GitHub Actions · Docker · Docker Hub · Kubernetes (k3s) · Ubuntu Server · Go

## Repository layout

```
.github/workflows/cicd.yaml   # 3-job pipeline: test → build → deploy
k8s/deployment.yaml           # 2 replicas, probes, resource limits
k8s/service.yaml              # NodePort 30091
```

## Setup

### 1. Server (one time)

- Ubuntu Server VM with [k3s](https://k3s.io) installed:
  ```bash
  curl -sfL https://get.k3s.io | sh -
  ```
- GitHub Actions self-hosted runner registered to this repository
  (**Settings → Actions → Runners → New self-hosted runner**) and installed as a service:
  ```bash
  sudo ./svc.sh install && sudo ./svc.sh start
  ```

### 2. Repository secrets

**Settings → Secrets and variables → Actions:**

| Secret | Value |
|---|---|
| `DOCKER_USERNAME` | Docker Hub username |
| `DOCKER_PASSWORD` | Docker Hub access token (Read & Write) |
| `KUBE_CONFIG` | Output of `sudo cat /etc/rancher/k3s/k3s.yaml` |

### 3. Deploy

Push to `master`, or run the workflow manually from the **Actions** tab.
The app is then available at `http://<VM_IP>:30091`.

## Verifying a deploy

```bash
# image currently running (should end with the latest commit SHA)
sudo kubectl get deployment podinfo -o jsonpath='{.spec.template.spec.containers[0].image}'; echo

# pods and rollout history
sudo kubectl get pods -l app=podinfo -o wide
sudo kubectl rollout history deployment/podinfo

# health endpoints
curl http://<VM_IP>:30091/healthz
curl http://<VM_IP>:30091/version
```

## Experiments

1. **Ship a change.** Change the UI message (`PODINFO_UI_MESSAGE` env var or the code), push, and watch the rolling update replace the pods one at a time.
2. **Break a test.** Make a unit test fail and push. The pipeline stops at `test`, and production keeps running the previous version.
3. **Roll back.** Run `kubectl rollout undo deployment/podinfo` and check the image tag returns to the previous commit.
4. **Kill a pod.** Run `kubectl delete pod <name>` and watch the Deployment recreate it automatically.

## Lessons learned

- A slow network link on the VM made GitHub Actions time out while downloading actions (about 13 KB/s). Moving build and push to GitHub-hosted runners removed the VM's network from the critical path.
- `sudo` in a workflow fails because there is no terminal to type a password. A kubeconfig secret avoids the need for root access.
- k3s uses containerd, not Docker, so images built locally with Docker are not visible to the cluster. The cluster always pulls from the registry.

