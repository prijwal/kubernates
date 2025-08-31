# Kubernetes Service

## What is a Kubernetes Service?

In Kubernetes, Pods are dynamic — they get replaced, rescheduled, and their IPs change. A Service gives you a stable way to reach those Pods.

- **Stable endpoint**: Provides a fixed IP/DNS so clients don’t chase Pod IPs.
- **Load balancing**: Distributes traffic across healthy Pod replicas.
- **Discovery**: Reach services by name inside the cluster (via DNS).
- **Selector-based mapping**: Routes to Pods that match specified labels.

> In short: A Service maps static access points (like DNS or Node IPs) to dynamic Pod IPs using **label selectors**.

---

## Types of Kubernetes Services

| Type         | Scope            | How you access it                         | Typical use case                       |
|--------------|------------------|-------------------------------------------|----------------------------------------|
| ClusterIP    | Internal only     | ClusterIP or DNS from inside the cluster  | Service-to-service internal traffic    |
| NodePort     | External via node | NodeIP:NodePort from outside              | Simple external access, dev/test       |
| LoadBalancer | External public   | Cloud LB public IP/hostname               | Production-grade external exposure     |

---

## How Traffic Flows

### NodePort

1. **Request**: External client calls `NodeIP:NodePort` on any cluster node.
2. **Selection**: Service uses selector to pick a healthy Pod.
3. **Routing**: Service forwards to Pod’s `targetPort`.
4. **Response**: Pod responds back through the node to the client.

### LoadBalancer

1. **Request**: External client hits cloud Load Balancer IP/hostname.
2. **Selection**: LB forwards to a node’s NodePort behind the Service.
3. **Routing**: Service selects a matching Pod and forwards to `targetPort`.
4. **Response**: Pod responds via LB back to the client.

### ClusterIP

1. **Request**: Another Pod calls the Service DNS or ClusterIP on service port.
2. **Selection**: Service finds Pods via label selector.
3. **Routing**: Service forwards to Pod’s `targetPort`.
4. **Response**: Pod responds back to the client Pod.

---

## NodePort Service YAML (inline comments)

```yaml
apiVersion: v1 
kind: Service
metadata:
  name: my-nodeport-service 
spec: # you give the port information 
  type: NodePort 
  selector:
    app: my-app # Any pod with the label app=my-app will be part of this Service and receive traffic through it.
  ports:
    - protocol: TCP   # Transport protocol
      port: 80        # The Service port (inside cluster). Other pods in the cluster talk to your service at service-name:80
      targetPort: 8080 # The container’s port (inside your pod). Our backend app port is usually binded to the containers same port, so it is the our backend service port. 
      nodePort: 30036  # External port on each node (range: 30000–32767) , we will access our service from this port (https://<nodeIP>:nodePort)
```

---

## LoadBalancer Service YAML (inline comments)

```yaml
apiVersion: v1 
kind: Service 
metadata:
  name: my-loadbalancer-service
spec:
  type: LoadBalancer
  selector:
    app: my-app 
  ports:
    - protocol: TCP 
      port: 80  # LB port 
      targetPort: 8080 
  # Note: Cloud LB typically routes to nodePorts under the hood.
  # You usually don't set nodePort manually here; the cloud integration automatically manages it.
```

---

## ClusterIP Service YAML (inline comments)

```yaml
apiVersion: v1
kind: Service  
metadata:
  name: my-clusterip-service
spec: 
  type: ClusterIP
  selector:
    app: my-app
  ports:
    - protocol: TCP
      port: 80        # Service port inside cluster
      targetPort: 8080 # Pod/container port
```

---

## Common Questions

### Can a cluster have multiple Services?
Yes — a Kubernetes cluster can have **many Services**, each targeting different sets of Pods. Services are independent objects and can coexist without conflict.

### Are Services tied to nodes?
No — Services are **not tied to specific nodes**. They are cluster-wide abstractions. Even NodePort services expose ports on all nodes, but the Service itself is not bound to any one node.

### What happens if multiple Pods match the selector?
The Service will **load balance** traffic across all matching Pods using kube-proxy (usually round-robin).

### Can multiple Services point to the same Pod?
Yes — as long as the selectors match, multiple Services can route traffic to the same Pod. This is useful for exposing different ports or protocols.

### What if a Pod doesn’t match the selector?
It won’t receive traffic from the Service. Only Pods with matching labels are part of the Service’s endpoint list.

### Can Services be created without selectors?
Yes — you can manually define `endpoints` for a Service without using selectors. This is called a **headless service** or external service mapping.
