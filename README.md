# Serveur Jenkins sur AWS avec Terraform et Ansible

Ce dépôt prépare la machine qui héberge Jenkins : Terraform la crée sur AWS, puis Ansible y installe Docker. C'est la première moitié d'un travail pratique d'études de janvier 2021. La seconde est le dépôt [pipeline](https://github.com/Meyer-Martin/pipeline), où ce Jenkins déploie à son tour des serveurs.

## À quoi ça sert

Les deux outils se complètent : Terraform décrit **ce qui existe** (machine, réseau), Ansible décrit **ce qu'il y a dedans** (paquets, utilisateurs, fichiers). Si le serveur est perdu, on le recrée avec deux commandes au lieu de suivre une procédure à la main.

```mermaid
flowchart LR
    T[Terraform] -->|crée| E[Instance EC2<br>Ubuntu 20.04, t2.large]
    T -->|crée| S[Security group<br>22, 80, 8080]
    A[Ansible, rôle web] -->|installe Docker par SSH| E
    E -.->|héberge ensuite| J[Jenkins]
    J -.-> P[dépôt pipeline]
```

Les flèches en pointillés ont été faites à la main pendant le TP et ne sont pas automatisées ici.

## Ce que fait le rôle Ansible `web`

1. Installe `docker-compose`, et Docker avec lui.
2. Ajoute l'utilisateur `ubuntu` au groupe `docker`.
3. Récupère le dépôt du cours, qui contient l'image Jenkins à construire.

## Fichiers

| Fichier | Rôle |
| --- | --- |
| `main.tf`, `variable.tf`, `output.tf` | Instance, security group, variables et adresse publique |
| `playbook.yml`, `roles/web/` | Configuration de la machine |
| `inventory.ini`, `ansible.cfg` | Machine cible et réglages d'Ansible |
| `Jenkinsfile` | Ébauche, sans étape |

## Utilisation

Il faut un compte AWS, une paire de clés SSH, Terraform et Ansible. L'instance `t2.large` est **facturée**. Remplacez la clé `tp_dev_ynov` dans `main.tf` par la vôtre, puis :

```bash
terraform init
terraform apply
# Reporter l'adresse affichée dans inventory.ini
ansible-playbook -i inventory.ini playbook.yml
```

## État et limites

Travail d'études non maintenu. En janvier 2027, la syntaxe du playbook a été vérifiée, mais le déploiement **n'a pas été rejoué**.

- Le security group n'est pas rattaché à l'instance, et ses règles d'entrée ne précisent aucune source.
- L'adresse du serveur se reporte à la main dans l'inventaire.
- La construction de l'image Jenkins et le lancement du conteneur ne sont pas automatisés.
- Le second pipeline demandé par l'énoncé (Ansible et Nginx) n'est pas dans ce dépôt.
- Le groupe `docker` donne l'équivalent des droits root : acceptable pour un TP, à limiter en production.
