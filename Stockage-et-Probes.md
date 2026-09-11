# Stockage persistant et probes de santé

## Pourquoi des PersistentVolumeClaims

Un pod Kubernetes est **éphémère** : à chaque redémarrage, crash ou mise à jour du Deployment, le pod est détruit et recréé — et avec lui, tout fichier écrit dans son filesystem local disparaît.

Or :
- Ollama télécharge des modèles de plusieurs gigaoctets (`llama3.2:3b`, `mistral:7b`, etc.) — les re-télécharger à chaque redémarrage serait extrêmement coûteux en temps et en bande passante.
- Open WebUI stocke sa base SQLite (utilisateurs, historique des conversations) dans `/app/backend/data`.

La **PersistentVolumeClaim** découple le stockage du cycle de vie du pod : elle réserve un espace de stockage (backé ici par un `PersistentVolume` de type `hostPath` sur le nœud Minikube) qui reste disponible même si le pod est supprimé et recréé. Le nouveau pod remonte le même volume et retrouve exactement les données laissées par l'ancien.

Dans ce projet, le binding entre PVC et PV est **statique** (`storageClassName: manual` + `volumeName` explicite) plutôt que dynamique, pour garantir que chaque PVC se lie toujours au même PV physique et éviter tout mélange de données entre les deux volumes — un piège rencontré en pratique : sans `volumeName` explicite, deux PV de taille identique peuvent se lier dans le mauvais ordre.

## Rôle des probes (startup, readiness, liveness)

Les trois probes répondent à des questions différentes sur l'état d'un conteneur :

- **Startup probe** : "le processus a-t-il fini de démarrer ?" Tant qu'elle échoue, les deux autres probes sont suspendues — indispensable ici car Open WebUI télécharge un modèle d'embedding au premier démarrage (peut prendre plusieurs dizaines de secondes), et une liveness probe classique le tuerait en boucle avant la fin du chargement.
- **Readiness probe** : "le conteneur peut-il recevoir du trafic *maintenant* ?" Si elle échoue, le pod est retiré des endpoints du Service (plus de trafic envoyé) sans être redémarré — utile pour une surcharge temporaire.
- **Liveness probe** : "le processus est-il bloqué/planté ?" Si elle échoue de façon persistante, Kubernetes redémarre le conteneur — seul mécanisme d'auto-guérison face à un deadlock applicatif.

Ce projet a d'ailleurs révélé en pratique la différence entre un "conteneur qui répond lentement" (readiness) et un "sous-processus tué par OOM" (`llama-server` killé par manque de RAM) — un cas que seule l'observation des logs et du statut `OOMKilled` du conteneur a permis de diagnostiquer, les probes seules ne donnant que le symptôme (connexion refusée).
