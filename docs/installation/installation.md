# Installation et configuration du serveur Kubernetes

## 1. Architecture

Le serveur de ce projet est un Home Lab basé sur Proxmox.

L'infrastructure Kubernetes est composée de trois machines virtuelles Debian 13 :

| Machine | Rôle | Adresse IP |
|---|---|---|
| `k8s-master` | Control Plane | `192.168.11.114` |
| `k8s-worker1` | Worker | `192.168.11.115` |
| `k8s-worker2` | Worker | `192.168.11.116` |

L'objectif est de disposer d'un cluster Kubernetes local qui servira de base à plusieurs projets.

## 2. Création des machines virtuelles

Les trois VM ont été créées sur Proxmox avec Debian 13.

Architecture :

```text
                    Proxmox
                       |
        +--------------+--------------+
        |              |              |
   k8s-master      k8s-worker1    k8s-worker2
   192.168.11.114  192.168.11.115  192.168.11.116
   Control Plane      Worker          Worker
