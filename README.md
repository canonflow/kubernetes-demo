# How To

## Install

1. Minikube
2. kubectl
3. Docker Desktop / OrbStack (mac os)

## Simple Command

1. Ensure you are already logged into your Docker account via the Docker CLI.
2. Update the image in `k8s/deployment.yaml` to match your username: `<username>/kubernetes-demo-api:latest`.
3. Modify the `USERNAME` value inside `deploy.sh`.
4. Execute the deployment by running `npm run deploy`.

## Step by Step

### 01 - Start the Minikube

- `minikube start`

### 02 - Get Active Node

- `kubectl get node`

  ```
  NAME       STATUS   ROLES           AGE   VERSION
  minikube   Ready    control-plane   14s   v1.35.1
  ```

### 03 - Get Cluster Info

- `kubectl cluster-info`

  ```
  Kubernetes control plane is running at https://127.0.0.1:32771
  CoreDNS is running at https://127.0.0.1:32771/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy
  ```

### 04 - Applying Kubernetes Manifest

- `kubectl apply -f k8s/`

  ```
  deployment.apps/kubernetes-demo-api unchanged
  service/kubernetes-demo-api-service unchanged
  ```

### 05 - Get Pods

- `kubectl get pods`

  ```
  NAME                                   READY   STATUS    RESTARTS   AGE
  kubernetes-demo-api-6794d7bd94-n9qq4   1/1     Running   0          49s
  kubernetes-demo-api-6794d7bd94-r7qzh   1/1     Running   0          49s
  ```

### 06 - Get Services

- `kubectl get services`

  ```
  NAME                          TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)          AGE
  kubernetes                    ClusterIP   10.96.0.1       <none>        443/TCP          5m4s
  kubernetes-demo-api-service   NodePort    10.107.185.34   <none>        3000:31661/TCP   3m10s
  ```

### 07 - Access the Service

- `minikube service kubernetes-demo-api-service`

  ```
    ┌───────────┬─────────────────────────────┬─────────────┬───────────────────────────┐
    │ NAMESPACE │            NAME             │ TARGET PORT │            URL            │
    ├───────────┼─────────────────────────────┼─────────────┼───────────────────────────┤
    │ default   │ kubernetes-demo-api-service │ 3000        │ http://192.168.49.2:31661 │
    └───────────┴─────────────────────────────┴─────────────┴───────────────────────────┘
    🔗  Starting tunnel for service kubernetes-demo-api-service.
    ┌───────────┬─────────────────────────────┬─────────────┬────────────────────────┐
    │ NAMESPACE │            NAME             │ TARGET PORT │          URL           │
    ├───────────┼─────────────────────────────┼─────────────┼────────────────────────┤
    │ default   │ kubernetes-demo-api-service │             │ http://127.0.0.1:53736 │
    └───────────┴─────────────────────────────┴─────────────┴────────────────────────┘
    🎉  Opening service default/kubernetes-demo-api-service in default browser...
    ❗  Because you are using a Docker driver on darwin, the terminal needs to be open to run it.
  ```

  | POD 1

  ```
    {
        "message": "Hello from a container!",
        "service": "hello-node",
        "pod": "kubernetes-demo-api-6794d7bd94-n9qq4",
        "time": "2026-03-25T15:46:58.980Z"
    }
  ```

  | POD 2

  ```
    {
        "message": "Hello from a container!",
        "service": "hello-node",
        "pod": "kubernetes-demo-api-6794d7bd94-r7qzh",
        "time": "2026-03-25T15:46:58.980Z"
    }
  ```

### 08 - Stop Minikube

- `minikube stop`
