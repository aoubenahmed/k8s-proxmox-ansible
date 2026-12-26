# Sécurité et accès distant

Ce document décrit les deux mesures mises en place pour protéger et administrer le serveur :

- **Fail2ban** protège le service SSH contre les attaques par force brute ;
- **Tailscale** permet d'administrer le serveur à distance via un VPN chiffré, sans ouvrir de port sur Internet.

```text
   Administrateur (hors réseau local)
              │
              │  tunnel chiffré Tailscale (WireGuard)
              ▼
         ┌──────────┐        ┌─────────────────────────┐
         │ Serveur  │ ─────▶ │ Cluster Kubernetes      │
         │ SSH :22  │        │ master, worker1, worker2│
         └──────────┘        └─────────────────────────┘
              ▲
              │  tentatives SSH répétées
              ✖  bannies par Fail2ban
         Attaquant
```

> Ces deux outils ont été configurés manuellement. Leur intégration dans des rôles Ansible fait partie des prochaines étapes.

---

## 1. Fail2ban

### Principe

Fail2ban surveille les journaux d'authentification. Lorsqu'une adresse IP accumule trop d'échecs de connexion dans un intervalle donné, il ajoute une règle de pare-feu qui la bannit pendant une durée définie.

La configuration repose sur des **jails** : une jail associe un service (ici `sshd`), un filtre qui reconnaît les échecs dans les journaux et une action de bannissement.

### Installation

```bash
sudo apt install fail2ban
sudo systemctl enable --now fail2ban
```

### Configuration de la jail SSH

La configuration est placée dans `/etc/fail2ban/jail.local`, qui surcharge `jail.conf` sans le modifier :

```ini
[sshd]
enabled  = true
port     = ssh
backend  = systemd
maxretry = 5
findtime = 10m
bantime  = 1h
```

Avec cette configuration, une adresse IP qui échoue 5 fois en moins de 10 minutes est bannie pendant 1 heure.

> Debian 13 n'écrit plus les journaux SSH dans `/var/log/auth.log` par défaut : `backend = systemd` permet à Fail2ban de lire les journaux de journald.

Après modification :

```bash
sudo systemctl restart fail2ban
```

### Vérification

```bash
# Jails actives
sudo fail2ban-client status

# Détail de la jail SSH : nombre d'échecs et IP bannies
sudo fail2ban-client status sshd
```

Débannir une adresse IP (par exemple après une erreur de mot de passe) :

```bash
sudo fail2ban-client set sshd unbanip <adresse-ip>
```

---

## 2. Tailscale

### Principe

Tailscale est un VPN basé sur le protocole **WireGuard**. Chaque machine qui rejoint le réseau privé (le *tailnet*) reçoit une adresse IP dans la plage `100.64.0.0/10`. Les machines communiquent par un tunnel chiffré, même derrière une box Internet (NAT).

Avantages :

- aucun port à ouvrir sur la box Internet ;
- seuls les appareils authentifiés dans le tailnet peuvent joindre le serveur ;
- le trafic d'administration est chiffré de bout en bout.

### Installation sur le serveur

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

`tailscale up` affiche un lien d'authentification qui rattache la machine au compte Tailscale.

Tailscale doit aussi être installé sur le poste de l'administrateur, connecté au même compte.

### Vérification

```bash
# Machines du tailnet et leur état
tailscale status

# Adresse IP Tailscale du serveur
tailscale ip -4
```

### Connexion à distance

Depuis n'importe quel appareil du tailnet :

```bash
ssh amine@100.x.y.z
```

où `100.x.y.z` est l'adresse renvoyée par `tailscale ip -4`.

---

## 3. Bonnes pratiques

- Ne jamais publier de clé d'authentification Tailscale dans le dépôt.
- Masquer les adresses IP publiques et les tokens `kubeadm join` dans les captures d'écran.
- Prochaines étapes envisagées :
  - authentification SSH par clé uniquement (`PasswordAuthentication no`) ;
  - rôles Ansible `fail2ban` et `tailscale` pour automatiser cette configuration ;
  - restriction de l'accès SSH à l'interface Tailscale.
