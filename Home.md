
Stack applicative composée d'**Ollama** (moteur d'inférence) et d'**Open WebUI** (interface de chat), déployée d'abord avec Docker Compose puis migrée vers Kubernetes (Minikube) en suivant les bonnes pratiques d'orchestration de conteneurs.

## Pages

- [[Architecture-Kubernetes]] — rôle de chaque ressource, communication entre services
- [[Stockage-et-Probes]] — PersistentVolumeClaims, startup/readiness/liveness probes
- [[Compose-vs-Kubernetes]] — comparaison Docker Compose / Kubernetes
- [[Fonctionnalites-Bonus]] — NetworkPolicy, PDB, HPA, GitHub Actions, Kustomize, Helm, Prometheus+Grafana

## Structure du dépôt

\`\`\`
k8s/            manifests bruts, numérotés par ordre d'exécution (00-14)
kustomize/      base + overlays development/production
helm/           chart Helm paramétrable
monitoring/     values.yaml pour kube-prometheus-stack
.github/        pipeline CI de validation
docker-compose.yaml
Dockerfile      image Ollama durcie (non-root, healthcheck)
\`\`\`

Voir aussi `REPORT.md` et `BONUS.md` à la racine du dépôt pour le rapport complet.