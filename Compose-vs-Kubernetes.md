# Docker Compose vs Kubernetes

| Aspect | Docker Compose | Kubernetes |
|---|---|---|
| **Portée** | Un seul hôte Docker | Un cluster d'un ou plusieurs nœuds (ici Minikube, un seul nœud, mais la même API scale à N nœuds) |
| **Découverte de service** | Nom du conteneur (`container_name`) sur un réseau bridge | DNS interne (CoreDNS) résolvant des `Service` indépendants des pods réels |
| **Auto-guérison** | `restart: unless-stopped` redémarre le conteneur, sans vérifier qu'il répond réellement | Probes (liveness/readiness/startup) + contrôleur de Deployment qui recrée activement tout pod manquant pour respecter le nombre de replicas désiré |
| **Stockage persistant** | Volumes nommés Docker, gérés directement par le moteur Docker de l'hôte | PersistentVolume/PersistentVolumeClaim, une couche d'abstraction qui découple la demande de stockage (PVC) de son implémentation réelle (PV — hostPath, disque cloud, NFS...) |
| **Scalabilité** | Manuelle (`docker compose up --scale`), pas d'ajustement automatique | HorizontalPodAutoscaler ajuste automatiquement le nombre de replicas selon une métrique (CPU ici) |
| **Configuration** | Variables d'environnement dans le fichier compose ou `.env` | ConfigMap/Secret séparés du Deployment, injectables et modifiables indépendamment |
| **Isolation réseau** | Réseaux bridge séparés, mais pas de règles fines par conteneur | NetworkPolicy : contrôle explicite de qui peut parler à qui, au niveau du label de pod |

En résumé : Compose reste idéal pour un développement local rapide sur une seule machine ; Kubernetes ajoute une couche d'orchestration (répartition sur plusieurs nœuds, auto-guérison réelle, scaling automatique, contrôle réseau fin) nécessaire dès qu'on vise un environnement de production résilient.
