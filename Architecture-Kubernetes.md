# Architecture Kubernetes

## Rôle de chaque ressource

| Ressource | Fichier | Rôle |
|---|---|---|
| **Namespace** | `k8s/00-namespace.yaml` | Isole toutes les ressources du projet (`projet-devops`) du reste du cluster — évite les collisions de noms avec d'autres projets partageant le même Minikube. |
| **ConfigMap** | `k8s/01-configmap.yaml` | Centralise la configuration non-sensible (ports, URL interne d'Ollama) injectée dans les conteneurs via `envFrom`, sans la coder en dur dans les manifests de déploiement. |
| **PersistentVolume / PersistentVolumeClaim** | `k8s/02-ollama-pv.yaml` … `k8s/05-openwebui-pvc.yaml` | Fournissent un stockage qui survit au cycle de vie d'un pod (détails : [[Stockage-et-Probes]]). |
| **Deployment (Ollama)** | `k8s/06-ollama-deployment.yaml` | Gère le pod exécutant le moteur Ollama : image, ressources CPU/RAM, probes de santé, montage du volume de modèles. |
| **Deployment (Open WebUI)** | `k8s/08-openwebui-deployment.yaml` | Gère le pod de l'interface web, connecté à Ollama via le réseau interne du cluster. |
| **Service (Ollama / Open WebUI)** | `k8s/07-ollama-service.yaml`, `k8s/09-openwebui-service.yaml` | Exposent chaque Deployment sous un nom DNS stable et une IP virtuelle interne (`ClusterIP`), indépendants du pod réellement en cours. |
| **Ingress** | `k8s/10-ingress.yaml` | Point d'entrée HTTP unique routant vers Open WebUI (`/`) et Ollama (`/ollama`) — alternative au port-forward. |

Les fichiers sont numérotés selon leur ordre d'exécution logique (`00` à `14`) : namespace et configuration d'abord, stockage ensuite, puis workloads, réseau, et enfin les contrôles bonus (NetworkPolicy, PDB, HPA).

## Communication entre les services

Dans Docker Compose, les conteneurs communiquent par leur `container_name` sur un réseau bridge partagé (`http://ollama:11434`). Kubernetes n'a pas de notion de "nom de conteneur" au niveau réseau : c'est le **Service** qui joue ce rôle.

Concrètement :
1. Le pod `open-webui` résout `ollama-service` via le DNS interne du cluster (CoreDNS), qui retourne l'IP virtuelle du Service.
2. Le Service redirige le trafic vers l'IP réelle du pod `ollama` actif (`kube-proxy` fait ce routage), même si ce pod est recréé ailleurs avec une IP différente.
3. Le port exposé par le Service (`80`) est différent du port réellement écouté par le conteneur (`11434`, via `targetPort`) — ce découplage permet de changer l'implémentation interne sans casser les clients.

Une **NetworkPolicy** (bonus) restreint en plus qui a le droit d'atteindre Ollama : seul le pod `open-webui` peut lui parler sur le port 11434, tout le reste est bloqué par défaut.