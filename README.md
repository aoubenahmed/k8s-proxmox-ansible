# Configuration du Server

Configuration et mise en place d'un **cluster Kubernetes** sur trois machines virtuelles Debian 13 hébergées sur Proxmox, réalisé dans le cadre d'un stage de Projet de Fin d'Année (PFA).

Ce serveur constitue l'infrastructure de base qui sera utilisée pour plusieurs projets futurs. La première étape consiste à construire une infrastructure Kubernetes fonctionnelle, automatisée et reproductible.

> **État actuel :** cluster Kubernetes opérationnel.
> **Prochaines étapes :** observabilité et sécurité.

---

## 1. Architecture

Le laboratoire est composé de trois VM Debian 13 :

| Machine       | Rôle          | IP               |
| ------------- | ------------- | ---------------- |
| `k8s-master`  | Control Plane | `192.168.11.114` |
| `k8s-worker1` | Worker        | `192.168.11.115` |
| `k8s-worker2` | Worker        | `192.168.11.116` |

### Architecture générale

```text
                         Proxmox
                            │
             ┌──────────────┼──────────────┐
             │              │              │
             ▼              ▼              ▼
       k8s-master       k8s-worker1    k8s-worker2
       192.168.11.114   192.168.11.115  192.168.11.116
             │              │              │
             │              │              │
             └──────────────┼──────────────┘
                            │
                       Kubernetes
                            │
                         Flannel
                       CNI Network
```

---

# 2. Objectifs

L'objectif de cette partie du projet est de construire une infrastructure locale permettant de :

* déployer Kubernetes sur plusieurs VM ;
* automatiser la configuration avec Ansible ;
* utiliser containerd comme Container Runtime ;
* mettre en place un réseau Kubernetes avec Flannel ;
* déployer et tester des applications dans le cluster ;
* disposer d'une infrastructure locale reproductible ;
* protéger l'accès SSH avec Fail2ban ;
* administrer le serveur à distance de façon sécurisée avec Tailscale ;
* préparer l'infrastructure pour l'observabilité et la sécurité.

---

# 3. Technologies utilisées

| Technologie        | Utilisation                        |
| ------------------ | ---------------------------------- |
| Proxmox            | Virtualisation                     |
| Debian 13          | Système des VM                     |
| Ansible            | Automatisation de la configuration |
| Kubernetes v1.36.3 | Orchestration                      |
| kubeadm            | Initialisation du cluster          |
| containerd 1.7.24  | Container Runtime                  |
| Flannel            | CNI / réseau Kubernetes            |
| kubectl            | Administration Kubernetes          |
| SSH                | Administration distante            |
| Fail2ban           | Protection SSH contre la force brute |
| Tailscale          | Accès distant via VPN (WireGuard)  |
| Git / GitHub       | Versionnement et documentation     |

---

# 4. Structure du projet

```text
.
├── ansible.cfg
├── group_vars
├── inventory
│   └── hosts.ini
├── playbooks
│   └── site.yml
├── README.md
└── roles
    ├── common
    │   ├── handlers
    │   └── tasks
    │       └── main.yml
    ├── containerd
    │   └── tasks
    │       └── main.yml
    ├── kubernetes
    │   └── tasks
    │       └── main.yml
    ├── master
    │   └── tasks
    │       └── main.yml
    └── worker
        └── tasks
            └── main.yml
```

---

# 5. Automatisation avec Ansible

La configuration initiale des trois machines a été automatisée avec Ansible.

L'objectif est d'éviter de configurer chaque VM manuellement et de pouvoir reproduire l'environnement à partir du dépôt Git.

## Rôles Ansible

### `common`

Configuration commune aux trois machines :

* configuration système ;
* paquets nécessaires ;
* configuration SSH ;
* paramètres nécessaires au fonctionnement de Kubernetes.

### `containerd`

Installation et configuration de containerd.

Le rôle configure notamment :

* containerd ;
* le runtime `runc` ;
* `SystemdCgroup = true` ;
* le chemin des plugins CNI vers `/opt/cni/bin`.

Cette configuration est importante pour assurer la compatibilité entre containerd et kubelet.

### `kubernetes`

Installation des composants Kubernetes :

* kubeadm ;
* kubelet ;
* kubectl.

Le rôle configure également le dépôt Kubernetes et gère les versions des paquets.

### `master`

Initialisation du control plane avec `kubeadm init`.

Le rôle configure également :

* le kubeconfig ;
* le réseau Flannel ;
* la génération de la commande `kubeadm join`.

### `worker`

Configuration des workers et intégration au cluster avec :

```bash
kubeadm join
```

Le rôle vérifie également si le worker est déjà membre du cluster afin d'éviter un nouveau `join` inutile lors d'une nouvelle exécution.

---

# 6. Déploiement du cluster

Le déploiement complet peut être lancé depuis la machine d'administration avec :

```bash
ansible-playbook -i inventory/hosts.ini playbooks/site.yml
```

L'architecture Ansible permet de rejouer le playbook sans recréer inutilement les composants déjà configurés.

L'automatisation a également permis de corriger plusieurs problèmes rencontrés pendant la mise en place du cluster :

* mauvais groupe d'inventaire pour les workers ;
* incompatibilité des cgroup drivers ;
* mauvais chemin des plugins CNI ;
* gestion du kubeconfig ;
* problèmes d'idempotence lors des reruns ;
* gestion du `kubeadm join` sur les workers ;
* gestion des versions Kubernetes et des dépôts APT.

---

# 7. Configuration du cluster Kubernetes

Le cluster utilise :

```text
Kubernetes:       v1.36.3
Container Runtime: containerd 1.7.24
CNI:              Flannel
OS:               Debian GNU/Linux 13
```

### Vérification des nœuds

```bash
kubectl get nodes -o wide
```

Résultat attendu :

```text
NAME          STATUS   ROLES           VERSION   INTERNAL-IP
k8s-master    Ready    control-plane   v1.36.3   192.168.11.114
k8s-worker1   Ready    <none>          v1.36.3   192.168.11.115
k8s-worker2   Ready    <none>          v1.36.3   192.168.11.116
```

Les trois nœuds sont actuellement `Ready`.

---

# 8. Composants Kubernetes

Les composants principaux du control plane sont opérationnels :

* etcd ;
* kube-apiserver ;
* kube-controller-manager ;
* kube-scheduler.

Les composants nécessaires au fonctionnement des workers sont également opérationnels :

* kube-proxy ;
* Flannel ;
* CoreDNS.

Vérification :

```bash
kubectl get pods -A
```

Tous les pods système sont actuellement en état `Running`.

---

# 9. Vérification de etcd

etcd est le datastore utilisé par Kubernetes.

Une vérification de santé a été réalisée directement dans le conteneur etcd :

```text
https://127.0.0.1:2379 is healthy
```

Cela confirme que etcd fonctionne correctement et accepte les propositions.

---

# 10. Vérification du Kubernetes API Server

Le Kubernetes API Server écoute actuellement sur :

```text
*:6443
```

Vérification :

```bash
ss -lntp | grep 6443
```

Le processus `kube-apiserver` est actif et écoute sur le port `6443`.

---

# 11. Réseau Kubernetes

Flannel est utilisé comme CNI.

Les pods utilisent le réseau :

```text
10.244.0.0/16
```

Exemple :

```text
k8s-master   → 10.244.0.x
k8s-worker1  → 10.244.1.x
k8s-worker2  → 10.244.2.x
```

Le réseau inter-pods a été vérifié avec succès.

---

# 12. Test avec une application

Pour vérifier que le cluster peut réellement exécuter une application, un déploiement Nginx a été créé.

```bash
kubectl apply -f nginx-deployement.yaml
```

Vérification :

```bash
kubectl get deployments
```

Résultat :

```text
NAME    READY   UP-TO-DATE   AVAILABLE
nginx   2/2     2            2
```

Les deux replicas ont été distribués sur les workers :

```text
nginx-cd54446c4-cx4tm    Running    k8s-worker1
nginx-cd54446c4-nhwmb    Running    k8s-worker2
```

Cela valide notamment :

* le scheduling Kubernetes ;
* le fonctionnement des workers ;
* le réseau CNI ;
* le runtime containerd ;
* le fonctionnement de kubelet.

---

# 13. Kubeconfig

L'administration du cluster se fait avec `kubectl`.

Le kubeconfig administrateur est :

```text
/etc/kubernetes/admin.conf
```

Pour l'utiliser temporairement dans un shell :

```bash
export KUBECONFIG=/etc/kubernetes/admin.conf
```

Pour l'utilisateur `amine`, le kubeconfig peut également être configuré dans :

```text
~/.kube/config
```

Ainsi, les commandes `kubectl` peuvent être exécutées directement sans travailler en root.

---

# 14. Idempotence

L'un des objectifs importants du projet est de rendre l'infrastructure reproductible.

Le playbook Ansible a été rejoué après le déploiement initial afin de vérifier son comportement.

Les composants déjà configurés ne sont pas recréés inutilement.

La gestion des workers permet notamment de détecter :

```text
/etc/kubernetes/kubelet.conf
```

et d'éviter de lancer un nouveau `kubeadm join` lorsque le worker est déjà intégré au cluster.

---

# 15. Sécurité et accès distant

Deux mesures protègent et facilitent l'administration du serveur :

* **Fail2ban** surveille les connexions SSH et bannit automatiquement les adresses IP qui accumulent les échecs (attaques par force brute) ;
* **Tailscale** relie le serveur et le poste d'administration par un VPN chiffré (WireGuard), ce qui permet d'y accéder à distance sans ouvrir de port sur Internet.

```text
Administrateur ──(tunnel Tailscale chiffré)──▶ Serveur (SSH) ──▶ Cluster Kubernetes
                                                   ▲
Attaquant ──(tentatives SSH répétées)──✖ bannies par Fail2ban
```

Vérifications :

```bash
sudo fail2ban-client status sshd
tailscale status
```

Détails de l'installation et de la configuration : [docs/security/securite-acces.md](docs/security/securite-acces.md).

---

# 16. État actuel

### Infrastructure

* [x] VM Proxmox créées
* [x] Debian 13 installé
* [x] Réseau configuré
* [x] SSH configuré
* [x] Ansible configuré
* [x] Containerd installé
* [x] Kubernetes installé
* [x] Control plane initialisé
* [x] Workers intégrés
* [x] Flannel installé
* [x] CoreDNS opérationnel
* [x] Tests Kubernetes effectués
* [x] Déploiement Nginx testé
* [x] SSH protégé par Fail2ban
* [x] Accès distant via Tailscale

### À venir

* [ ] Observabilité
* [ ] Monitoring
* [ ] Centralisation des logs
* [ ] Alerting
* [ ] Sécurisation du cluster
* [ ] Hardening des VM
* [ ] Gestion des secrets
* [ ] Tests de sécurité

---

# 17. Prochaine étape

La construction de base du serveur Kubernetes est terminée.

La prochaine phase du projet sera consacrée à **l'observabilité et à la sécurité de l'infrastructure**.

L'objectif sera notamment de pouvoir :

```text
Infrastructure
      │
      ├── Monitoring
      │
      ├── Logs
      │
      ├── Alerting
      │
      └── Security
```

Une fois cette infrastructure finalisée, elle servira de base aux projets applicatifs qui seront déployés sur cette plateforme.

---

## Auteur

**Amine Oubenahmed**

Stage PFA — Kubernetes / Ansible / DevOps

---

## Licence

Ce projet est destiné à l'apprentissage, à l'expérimentation et à la construction d'une infrastructure DevOps locale.

