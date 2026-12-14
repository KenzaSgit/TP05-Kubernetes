# TP N°5 – Kubernetes | DevOps
**Module :** DevOps 
**TP :** N°5 – Kubernetes 
**Année universitaire :** 2026–2027
## Présentation

Ce dépôt présente la réalisation du TP N°5 consacré à Kubernetes dans le cadre du module DevOps.

L'objectif est de découvrir et de mettre en pratique les fonctionnalités essentielles de Kubernetes pour déployer, configurer, exposer et gérer des applications conteneurisées dans un cluster local.

Le TP est organisé en trois exercices progressifs couvrant les principaux mécanismes de l'orchestration de conteneurs.

## Objectifs

- Créer et gérer des Pods et des Deployments.
- Comprendre les mécanismes d'auto-réparation de Kubernetes.
- Exposer les applications avec des Services.
- Gérer la mise à l'échelle des applications.
- Effectuer des mises à jour progressives et des retours arrière.
- Configurer les applications avec ConfigMaps et Secrets.
- Déployer une architecture composée de plusieurs services.

## Contenu du TP

| Exercice | Thème | Notions principales |
|---|---|---|
| 01 | Pods et Deployments | Pods, ReplicaSets, ressources, probes et auto-réparation |
| 02 | Services et Scaling | ClusterIP, DNS, Redis, réplication, Rolling Update et Rollback |
| 03 | Configuration et architecture multi-services | ConfigMaps, Secrets, Flask, PostgreSQL, Nginx et volumes |

## Architecture du dépôt

```text
TP-Kubernetes/
│
├── README.md
├── TP_Kubernetes.md
├── app-visites/
│   ├── app.py
│   ├── Dockerfile
│   └── requirements.txt
│
├── ex1/
│   ├── pod-nginx.yaml
│   ├── pod-visites.yaml
│   └── deployment-visites.yaml
│
├── ex2/
│   ├── redis.yaml
│   ├── visites-service.yaml
│   └── visites-v2.yaml
│
└── ex3/
    ├── api/
    ├── api-deployment.yaml
    ├── db/
    ├── db.yaml
    ├── demo-pod.yaml
    ├── proxy/
    └── proxy.yaml
```

## Technologies utilisées

- **Ubuntu** : environnement de travail.
- **Docker** : construction des images conteneurisées.
- **Kubernetes** : orchestration des applications.
- **Kind** : exécution d'un cluster Kubernetes local.
- **kubectl** : gestion et administration du cluster.
- **Python / Flask** : développement des applications.
- **Redis** : stockage partagé du compteur de visites.
- **PostgreSQL** : gestion des données.
- **Nginx** : serveur Web et proxy inverse.
- **YAML** : définition des ressources Kubernetes.

## Prérequis

Les outils suivants doivent être installés :

- Docker
- kubectl
- Kind

Vérifier leur disponibilité :

```bash
docker --version
kubectl version --client
kind version
```

## Exécution

Vérifier le cluster Kubernetes :

```bash
kubectl get nodes
```

Créer le namespace du TP :

```bash
kubectl create namespace tp-k8s
```

Les manifestes YAML sont organisés dans les dossiers `ex1`, `ex2` et `ex3`.

Pour déployer les ressources, appliquer les manifestes dans l'ordre des exercices, en respectant les dépendances entre les applications et leurs services.

Exemple :

```bash
kubectl apply -f ex1/ -n tp-k8s
```

