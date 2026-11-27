# Terraform — Présentation technique

Le projet comprend **deux environnements Proxmox indépendants** (`bm1` et `bm2`), chacun avec son propre provider, ses variables et ses déclarations de VM. Le code est issu de configurations déjà étudiées et est publié ici **sans état Terraform, identifiants réels ni secrets**.

## Fonction des fichiers

| Fichier | Rôle |
| --- | --- |
| `versions.tf` | Versions de Terraform et du provider Proxmox |
| `providers.tf` | Connexion au provider, paramétrée par variables |
| `variables.tf` | Types et paramètres de l'environnement et des VM |
| `existing_vms.tf` | Déclaration de ressources `proxmox_vm_qemu` via `for_each` |
| `main.tf` | Appel au module de métadonnées partagé |
| `outputs.tf` | Métadonnées de l'environnement et des VM |
| `modules/proxmox_vm/*` | Structuration et sortie de métadonnées réutilisables |

Le module partagé **ne contient pas de bloc `resource`** : les ressources Proxmox sont déclarées dans les deux environnements.

## Principe

La variable `managed_vms` est une map d'objets contenant `vmid`, `target_node`, `role`, `ip` et `managed_by`. Dans le dépôt public, sa valeur par défaut est une map vide. **Aucun inventaire réel de VM n'est publié.**

La présence de `description = "Imported existing VM (...)"` dans le code correspond au libellé de configuration historique ; **elle n'est pas une preuve d'exécution de `terraform import`**. La directive `ignore_changes = all` n'empêche pas Terraform de créer une ressource absente de l'état. Ne pas exécuter `apply` sur un environnement réel depuis ce dépôt.

## Évaluation documentée

Le contrôle historique du 29 août 2026 a établi deux états locaux complets à la lecture, avec **2 instances dans BM1 et 4 dans BM2**, soit **6 instances `proxmox_vm_qemu`** au total. Il a aussi observé une correspondance structurelle entre les deux blocs de ressources déclarés et les deux blocs présents dans ces états. Ces observations ne prouvent pas la création initiale des VM ni l'autorité actuelle de l'état.

## Limites d'utilisation

Ce dépôt est un livrable pédagogique de Master, **pas** un environnement d'exécution de production. Les `terraform.tfstate`, `*.tfvars`, tokens d'API et identifiants privés ne sont pas inclus. L'ancien paramétrage `pm_tls_insecure = true` a été conservé dans le code présenté ; il doit être remplacé par une validation TLS appropriée dans un usage de production.

La consultation et l'explication du code ne nécessitent aucune connexion aux serveurs Proxmox ni aucune commande Terraform.
