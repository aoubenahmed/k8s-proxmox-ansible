# Troubleshooting

Ce document présente les principaux problèmes rencontrés lors de la mise en place du cluster Kubernetes sur les trois VM Debian 13, ainsi que les corrections appliquées.

## 1. Workers non ciblés par Ansible

### Problème

Lors de l'exécution du playbook Ansible, les Workers n'étaient pas ciblés par le play de configuration.

Le playbook utilisait :

```yaml
hosts: workers
