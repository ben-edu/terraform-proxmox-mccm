# Gestion d'une infrastructure Proxmox avec Terraform

**Projet de Master Informatique — Infrastructure as Code (IaC)**

## Présentation

Ce dépôt présente l'utilisation de Terraform pour décrire et suivre des machines virtuelles dans deux environnements Proxmox indépendants : **BM1** et **BM2**.

L'infrastructure existait avant cette présentation. L'objectif est de montrer l'organisation déclarative, les ressources Terraform, la séparation des environnements, les variables, le module commun et l'analyse de l'état. **Ce dépôt ne prétend pas démontrer la création initiale des VM avec `terraform apply`.**

## Architecture

```text
                         Terraform
                             |
                 +-----------+-----------+
                 |                       |
          Environnement BM1       Environnement BM2
                 |                       |
          Provider Proxmox        Provider Proxmox
                 |                       |
          Ressources VM           Ressources VM
                 |                       |
             État BM1                 État BM2
                 \                       /
                   Module commun (métadonnées)
```

## Structure

```text
terraform/
├── environments/
│   ├── bm1/
│   │   ├── existing_vms.tf
│   │   ├── main.tf
│   │   ├── outputs.tf
│   │   ├── providers.tf
│   │   ├── variables.tf
│   │   └── versions.tf
│   └── bm2/
│       └── [mêmes six fichiers]
└── modules/
    └── proxmox_vm/
        ├── main.tf
        ├── outputs.tf
        └── variables.tf
```

Les ressources `proxmox_vm_qemu` sont déclarées dans chaque environnement à partir de la variable `managed_vms`. Le module `proxmox_vm` est utilisé ici pour **organiser et exposer des métadonnées** ; il ne crée pas lui-même de VM.

## Travail présenté

- Séparation de deux serveurs Proxmox en configurations Terraform indépendantes.
- Configuration du provider `Telmate/proxmox`.
- Définition des ressources `proxmox_vm_qemu`.
- Paramétrage avec des variables et `for_each`.
- Réutilisation d'un module local commun et exposition d'outputs.
- Organisation de fichiers Terraform State distincts (conservés hors dépôt).
- Analyse antérieure en lecture seule de l'état et des plans.

## Résultats de l'analyse antérieure

Une analyse documentée le **29 août 2026** sur les fichiers d'état locaux a identifié **six instances de ressources** : deux dans BM1 et quatre dans BM2. Les deux états avaient été lus dans un processus local et une comparaison structurelle entre configuration et état avait été effectuée.

Des analyses de plans ont été réalisées en lecture seule : les plans de configuration avec `refresh=false` n'indiquaient pas d'actions proposées dans ce périmètre, tandis que des analyses `refresh-only` avaient relevé des signaux de dérive sur les six instances suivies.

**Limites :** ces résultats historiques ne prouvent ni un `terraform apply` réussi, ni la création initiale des VM avec Terraform, ni la fraîcheur ou l'autorité actuelle des états, ni la couverture complète de l'infrastructure de production.

## Sécurité et consultation

Seuls les fichiers de configuration `.tf` non sensibles sont publiés. Les états `*.tfstate`, paramètres réels `*.tfvars`, tokens d'API, secrets, clés, adresses et identifiants opérationnels restent hors Git.

Le provider utilise des variables d'identification dont les valeurs ne figurent pas dans ce dépôt. La configuration historique contient `pm_tls_insecure = true` par défaut : **ce réglage n'est pas une recommandation pour la production** ; une vérification TLS avec certificats approuvés est préférable.

**Projet de présentation pédagogique uniquement.** Ne pas exécuter `terraform apply`, `destroy`, `import` ou déplacer un state en utilisant ce dépôt contre des serveurs réels. Les blocs de ressources sont du vrai code Terraform et pourraient modifier l'infrastructure si un opérateur les exécutait avec des identifiants et un état non adaptés.

## Documentation

Consulter [la présentation technique](terraform/README.md) pour le rôle des fichiers et les limites de l'exemple.
