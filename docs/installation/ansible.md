# Automatisation avec Ansible

## 1. Objectif

Ansible est utilisé pour automatiser la configuration des trois VM Debian
qui composent le Home Lab Kubernetes.

L'objectif est d'éviter de configurer manuellement chaque machine et de
rendre l'installation reproductible.

Architecture :

- `k8s-master` : 192.168.11.114
- `k8s-worker1` : 192.168.11.115
- `k8s-worker2` : 192.168.11.116

---

## 2. Structure Ansible

Le projet utilise une organisation basée sur des rôles :

```text
.
├── ansible.cfg
├── group_vars
├── inventory
│   └── hosts.ini
├── playbooks
│   └── site.yml
└── roles
    ├── common
    ├── containerd
    ├── kubernetes
    ├── master
    └── worker
