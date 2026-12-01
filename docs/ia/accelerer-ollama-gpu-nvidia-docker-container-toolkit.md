---
title: Accélérer Ollama avec le GPU NVIDIA dans Docker (NVIDIA Container Toolkit)
date: 2026-12-01
author: Nicolas BODAINE
tags:
  - ia
  - ollama
  - docker
  - nvidia
  - gpu
difficulty: intermédiaire
os: Ubuntu Server 24.04
status: publié
---

# Accélérer Ollama avec le GPU NVIDIA dans Docker (NVIDIA Container Toolkit)

!!! abstract "Résumé"
    Ce TP montre comment donner accès au GPU NVIDIA d'un serveur Ubuntu aux conteneurs Docker grâce au NVIDIA Container Toolkit, puis comment lancer Ollama en mode GPU et vérifier que le modèle tourne bien sur la carte graphique.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| OS / Environnement | Ubuntu Server 24.04, Docker Engine, GPU NVIDIA |
| Dernière mise à jour | 2026-12-01 |

## Contexte

Sur CPU seul, un LLM répond lentement. Avec un GPU NVIDIA, la génération est souvent bien plus rapide. Un conteneur Docker n'a pas accès au GPU par défaut : il faut installer le **NVIDIA Container Toolkit**, qui expose les pilotes de l'hôte aux conteneurs.

Ce TP complète [l'installation d'Ollama](installer-utiliser-ollama-llm-local.md) en version conteneurisée.

## Prérequis

- Un serveur Ubuntu avec une carte NVIDIA (réelle ou GPU passthrough dans une VM).
- Le **pilote NVIDIA** installé sur l'hôte : `nvidia-smi` doit afficher votre carte.
- Docker Engine installé (voir la [documentation Docker](https://docs.docker.com/engine/install/ubuntu/)).
- Un utilisateur avec les droits `sudo`.

!!! note "Pas besoin du CUDA Toolkit sur l'hôte"
    Seul le pilote NVIDIA est requis sur l'hôte. Les bibliothèques CUDA sont fournies par l'image du conteneur.

## Procédure

### Étape 1 : Vérifier le pilote NVIDIA sur l'hôte

```bash
nvidia-smi
```

!!! success "Résultat attendu"
    Un tableau listant votre GPU, la version du pilote et la version de CUDA prise en charge. Si la commande échoue, installez d'abord le pilote (`sudo ubuntu-drivers install`, puis redémarrez).

### Étape 2 : Ajouter le dépôt du NVIDIA Container Toolkit

Commandes issues de la documentation officielle NVIDIA :

```bash
sudo apt-get update && sudo apt-get install -y --no-install-recommends curl gnupg2

curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey \
  | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg

curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list \
  | sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' \
  | sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
```

### Étape 3 : Installer le toolkit

```bash
sudo apt-get update
sudo apt-get install -y nvidia-container-toolkit
```

### Étape 4 : Configurer Docker pour utiliser le runtime NVIDIA

```bash
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

La première commande modifie `/etc/docker/daemon.json` pour déclarer le runtime `nvidia` ; le redémarrage de Docker applique la configuration.

```bash
cat /etc/docker/daemon.json
```

### Étape 5 : Tester l'accès au GPU depuis un conteneur

```bash
sudo docker run --rm --gpus all ubuntu nvidia-smi
```

!!! success "Résultat attendu"
    Le même tableau `nvidia-smi` que sur l'hôte, affiché depuis le conteneur.

### Étape 6 : Lancer Ollama avec le GPU

```bash
sudo docker run -d --gpus=all \
  -v ollama:/root/.ollama \
  -p 11434:11434 \
  --name ollama \
  ollama/ollama
```

Avec Docker Compose, l'équivalent est :

```yaml title="compose.yaml"
services:
  ollama:
    image: ollama/ollama
    ports:
      - "11434:11434"
    volumes:
      - ollama:/root/.ollama
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]

volumes:
  ollama:
```

!!! warning "Sécurité"
    Le mapping `-p 11434:11434` expose l'API Ollama, qui n'a pas d'authentification, sur toutes les interfaces. Sur un serveur accessible, limitez-le avec `-p 127.0.0.1:11434:11434` ou placez un reverse proxy devant.

### Étape 7 : Télécharger et exécuter un modèle

```bash
sudo docker exec -it ollama ollama run llama3.2
```

Posez une question, puis quittez avec `/bye`.

## Vérification

Pendant qu'un modèle est chargé, dans un second terminal :

```bash
sudo docker exec ollama ollama ps
nvidia-smi
```

!!! success "Résultat attendu"
    - La colonne `PROCESSOR` de `ollama ps` indique `100% GPU`.
    - `nvidia-smi` montre une consommation de mémoire vidéo et un processus Ollama.

Consultez aussi les journaux : `sudo docker logs ollama | grep -i -E "gpu|cuda"`.

## Dépannage

| Symptôme | Piste |
|----------|-------|
| `could not select device driver "" with capabilities: [[gpu]]` | Toolkit non installé ou Docker non redémarré après l'étape 4. |
| `nvidia-smi` échoue dans le conteneur | Vérifier le pilote sur l'hôte (étape 1) et le contenu de `/etc/docker/daemon.json`. |
| `ollama ps` affiche `100% CPU` | Conteneur lancé sans `--gpus=all`, ou modèle trop gros pour la mémoire vidéo (il est alors réparti CPU/GPU). |
| Le GPU disparaît après un certain temps | Consulter la section de dépannage GPU de la documentation Ollama (Docker/cgroups). |

## Nettoyage

```bash
sudo docker rm -f ollama
sudo docker volume rm ollama   # supprime aussi les modèles téléchargés
```

## Ressources

- [NVIDIA Container Toolkit — Installation](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html) — Procédure officielle d'installation et de configuration
- [Ollama — Docker](https://docs.ollama.com/docker) — Utilisation officielle d'Ollama en conteneur
- [Docker — GPU support avec Compose](https://docs.docker.com/compose/how-tos/gpu-support/) — Réservation de GPU dans un fichier Compose
