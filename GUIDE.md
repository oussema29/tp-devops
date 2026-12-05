# Guide du TP DevOps — ce qui est fait, ce qui reste pour vous

Projet : `C:\tp\tp-devops` — dépôt GitHub : https://github.com/oussema29/tp-devops (privé)

## 1. Ce qui est déjà réalisé (avec preuves)

| TP | Réalisé | Preuve à citer |
|----|---------|----------------|
| Installation | Git, Python, Docker, kubectl, gh présents ; Minikube installé (winget) | `docker version`, `minikube version` |
| Projet | Code du chapitre 2 recréé, 8 tests verts en local, flake8 propre | `pytest tests/ -v` |
| TP1 | Dépôt, workflow CI, échec provoqué (TVA 0.18) puis corrigé, job `deploy`, PR `feature/remise`, protection de `main` | onglet **Actions** du dépôt |
| TP2 | Image `tp-api:1.0`, `docker compose` API + PostgreSQL, produit créé, persistance après `down` prouvée | `docker compose ps`, `GET /produits` |
| TP3 | Cluster Minikube, manifests appliqués (3 pods + Service), pod supprimé puis recréé, scale à 5, rolling update 2.0.0 puis `rollout undo` | `kubectl get pods`, `kubectl rollout history deployment/tp-api` |

### Piège rencontré (à mentionner, c'est un vrai point de compréhension)
La 1re exécution CI a échoué avec `ModuleNotFoundError: No module named 'app'` : `pytest tests/` ne met pas la
racine du projet dans le chemin des imports (contrairement à `python -m pytest`). Correction : `pytest.ini`
avec `pythonpath = .`. Le cours ne le signale pas.

### Historique des exécutions CI (heures réelles, non modifiées)
1. « Ajout du pipeline CI » : rouge (ModuleNotFoundError)
2. « Mise à jour du taux de TVA » : rouge (même cause)
3. « Correction des imports pytest » : rouge, **3 tests en échec** (`assert 18.0 == 19.0`) → c'est la capture du TP
4. « Correction du taux de TVA » : vert
5. « Ajout du job deploy » : vert, 2 jobs

## 2. Ce que VOUS devez faire vous-même

1. **Captures d'écran** (je ne peux pas les produire à votre place, et elles doivent être les vôtres) :
   - TP1 : onglet Actions avec les deux jobs verts (run « Ajout du job deploy ») ; un run rouge avec `E assert 18.0 == 19.0`
     (run « Correction des imports pytest ») ; la PR #1 avec `deploy` ignoré (skipped).
   - TP2 : `docker compose ps` + `curl.exe http://localhost:8000/produits`.
   - TP3 : pod supprimé puis recréé ; `kubectl get pods` avec 5 réplicas.
2. **Réponses aux questions** de chaque TP (4.6, 5.4, 6.5) : relisez le cours, formulez avec vos mots. Les corrections
   du PDF servent à vérifier, pas à recopier.
3. **Commentaires du `ci.yml`, Dockerfile, deployment.yaml** : ils sont commentés ; lisez-les ligne par ligne
   pour pouvoir les expliquer à l'oral.
4. **Si vous voulez de vrais commits espacés** : refaites vous-même, à votre rythme, la boucle du TP1
   (casser `TAUX_TVA`, `git commit -am`, `git push`, lire le journal rouge, corriger). Commandes :
   ```
   git commit -am "Mise à jour du taux de TVA"
   git push
   ```
5. **Rendu / partage** : donnez à l'enseignant l'accès au dépôt privé (Settings › Collaborators) ou rendez-le public.
6. **Fin de séance** : `minikube stop` (ou `minikube delete`), `docker compose down`.

### Point à refaire par vous pour la capture TP3
Je n'ai pas pu montrer la répartition de charge (champ `hote` qui change) : `kubectl port-forward` reste collé à un seul pod.
Lancez `minikube service tp-api-service --url` (terminal ouvert), puis dans un autre :
`for ($i=0; $i -lt 6; $i++) { curl.exe -s <url> ; "" }`.
Le cluster est arrêté (`minikube stop`) : relancez avec `minikube start`, les pods reviennent tout seuls.

## 3. Commandes de référence (rejouer les TP)

```
# Local
python -m venv .venv ; .venv\Scripts\activate ; pip install -r requirements.txt ; pytest tests/ -v

# TP2
docker build -t tp-api:1.0 .
docker compose up --build -d ; docker compose ps
curl.exe http://localhost:8000/produits
docker compose down        # garde le volume
docker compose down -v     # supprime les données

# TP3
minikube start --driver=docker
minikube image load tp-api:1.0
kubectl apply -f k8s/deployment.yaml
kubectl get pods
minikube service tp-api-service --url
kubectl delete pod <nom>   # auto-réparation
kubectl scale deployment tp-api --replicas=5
```

## 4. Dépannage rencontré
- `docker` : « failed to connect to the docker API » → Docker Desktop n'était pas démarré.
- Minikube absent au départ → `winget install Kubernetes.minikube`, puis ouvrir un **nouveau** terminal (PATH).
- Le premier `minikube start` est long (téléchargement de l'image de base).
