# Architecture de l'infrastructure

## 1. Vue générale

Ce projet consiste à construire une infrastructure Kubernetes locale sur trois machines virtuelles Debian 13 hébergées sur un serveur Proxmox.

L'infrastructure constitue la base de la plateforme qui sera utilisée pour héberger et tester différents projets DevOps et applicatifs.

```text
                         Proxmox
                            │
          ┌─────────────────┼─────────────────┐
          │                 │                 │
          ▼                 ▼                 ▼
    k8s-master         k8s-worker1       k8s-worker2
    192.168.11.114     192.168.11.115     192.168.11.116
          │                 │                 │
          │                 │                 │
          └─────────────────┼─────────────────┘
                            │
                       Kubernetes
                            │
                         Flannel
                            │
                    Pod Network 10.244.0.0/16
```

## 2. Machines virtuelles

| Machine       | IP               | Rôle                     |
| ------------- | ---------------- | ------------------------ |
| `k8s-master`  | `192.168.11.114` | Kubernetes Control Plane |
| `k8s-worker1` | `192.168.11.115` | Kubernetes Worker        |
| `k8s-worker2` | `192.168.11.116` | Kubernetes Worker        |

Les trois machines utilisent :

* Debian GNU/Linux 13 (Trixie)
* Kubernetes v1.36.3
* containerd 1.7.24

## 3. Control Plane

Le nœud `k8s-master` héberge les composants principaux du control plane :

* kube-apiserver
* etcd
* kube-scheduler
* kube-controller-manager

Il est également utilisé pour administrer le cluster avec `kubectl`.

Le Kubernetes API Server est accessible sur le port :

```text
6443
```

et etcd utilise notamment :

```text
2379  → Client API
2380  → Peer communication
```

## 4. Workers

Les nœuds `k8s-worker1` et `k8s-worker2` exécutent les workloads Kubernetes.

Chaque worker possède notamment :

* kubelet
* kube-proxy
* containerd
* Flannel

Les applications déployées dans le cluster peuvent être réparties automatiquement entre les workers par le scheduler Kubernetes.

## 5. Container Runtime

Le runtime utilisé par Kubernetes est :

```text
containerd 1.7.24
```

La configuration utilise le driver cgroup :

```text
SystemdCgroup = true
```

Cette configuration permet d'assurer la cohérence entre containerd et kubelet.

Les plugins CNI sont configurés dans :

```text
/opt/cni/bin
```

## 6. Réseau Kubernetes

Le cluster utilise **Flannel** comme plugin CNI.

Le réseau des Pods est :

```text
10.244.0.0/16
```

Flannel permet aux Pods situés sur différents nœuds de communiquer entre eux.

Exemple :

```text
k8s-master
    │
    └── Pods : 10.244.0.x

k8s-worker1
    │
    └── Pods : 10.244.1.x

k8s-worker2
    │
    └── Pods : 10.244.2.x
```

## 7. Services Kubernetes

Le cluster utilise également les composants standards Kubernetes :

* CoreDNS pour la résolution DNS interne ;
* kube-proxy pour la communication avec les Services ;
* Flannel pour le réseau des Pods.

Le Service Kubernetes principal utilise :

```text
10.96.0.1
```

## 8. Vérification de l'architecture

L'état des nœuds peut être vérifié avec :

```bash
kubectl get nodes -o wide
```

Les trois nœuds doivent être dans l'état :

```text
Ready
```

Les composants système peuvent être vérifiés avec :

```bash
kubectl get pods -A
```

Les composants essentiels du cluster doivent être dans l'état :

```text
Running
```

## 9. État actuel

L'infrastructure Kubernetes de base est opérationnelle :

* [x] 3 VM Debian 13
* [x] Kubernetes v1.36.3
* [x] containerd
* [x] Control Plane
* [x] 2 Workers
* [x] Flannel
* [x] CoreDNS
* [x] Communication entre les nœuds
* [x] Déploiement d'une application Nginx

Les prochaines étapes de l'infrastructure sont :

* [ ] Observabilité
* [ ] Monitoring
* [ ] Centralisation des logs
* [ ] Alerting
* [ ] Sécurité
* [ ] Hardening du cluster

