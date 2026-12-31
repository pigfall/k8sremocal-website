# k8sremocal

> A Telepresence alternative for Kubernetes local development that needs no TUN device.

k8sremocal connects your local environment to a Kubernetes cluster and intercepts traffic destined for selected deployments, routing it straight to the processes running on your machine. You can develop and debug locally against real cluster traffic without rebuilding images or redeploying workloads.

![k8sremocal demo: intercepting cluster traffic to a local process](.github/assets/readme-demo.gif)

This repository contains the static website for k8sremocal: https://k8sremocal.tangbe.me/

> **Note:** The k8sremocal core project is not open sourced. If you prefer an open source alternative, choose [Telepresence](https://www.telepresence.io/).

## Quick start

Requirements:

- A kubeconfig with access to the target Kubernetes cluster.
- Local privileges to configure host DNS and routing. On macOS and Linux, run the local client with `sudo`.
- macOS or Linux for the local client.

Deploy the agent DaemonSet:

```sh
k8sremocal deploy --kubeconfig ~/.kube/config
```

Start a local process on the port you want to intercept (for example, port `8080`), then run the local client:

```sh
sudo k8sremocal run \
  --kubeconfig ~/.kube/config \
  --interception default/my-deployment:8080:8080
```

Traffic to pods of Deployment `default/my-deployment` on port `8080` is redirected to the local process listening on `127.0.0.1:8080`.

Intercept multiple deployments or restrict interception to matching HTTP headers:

```sh
sudo k8sremocal run \
  --kubeconfig ~/.kube/config \
  --interception default/api:8080:8080 \
  --interception default/web:3000:3000 \
  --custom-header x-debug=true
```
