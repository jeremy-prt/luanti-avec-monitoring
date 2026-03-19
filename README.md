# TP7 - Serveur Luanti avec monitoring

## C'est quoi ce projet ?

On a un **serveur de jeu** (Luanti, c'est comme Minecraft open-source) qui tourne dans Docker.
On veut **surveiller** si le serveur fonctionne bien, donc on ajoute des outils de monitoring.
Et on fait une **page web** pour que les joueurs sachent comment se connecter.

Au final on a **4 programmes** qui tournent ensemble dans Docker :

| Programme | Il fait quoi | Tu y accedes ou |
|---|---|---|
| **Luanti** | Le serveur de jeu | Port 30000 (via le client Luanti) |
| **Prometheus** | Il surveille Luanti (collecte des stats) | http://localhost:9090 |
| **Grafana** | Il affiche les stats en jolis graphiques | http://localhost:3000 (login: admin/admin) |
| **Nginx** | Il sert la page d'accueil du serveur | http://localhost:8080 |

## C'est quoi chaque outil ?

- **Docker Compose** : un fichier YAML qui dit "lance moi ces 4 programmes en meme temps et connecte-les entre eux"
- **Prometheus** : il va toquer a la porte de Luanti toutes les 5 secondes et demande "t'es vivant ? combien de trucs tu fais ?" et stocke les reponses
- **Grafana** : il prend les donnees de Prometheus et les transforme en graphiques lisibles
- **Nginx** : un serveur web tout simple qui affiche une page HTML

## Ce que j'ai fait, dans l'ordre

### Etape 1 : Le Dockerfile (compiler Luanti)

Luanti existe deja comme programme, mais la version de base ne parle pas a Prometheus.
Donc on doit le **compiler nous-memes** avec une option speciale activee.

C'est comme si tu voulais une voiture avec GPS integre : le constructeur ne le met pas par defaut, donc tu dois la commander avec l'option.

Le Dockerfile fait ca en **2 etapes** (multi-stage build) :
1. **Etape de construction** : on installe tous les outils (cmake, compilateur...), on telecharge le code source de Luanti, on le compile avec l'option `-DENABLE_PROMETHEUS=ON`
2. **Etape finale** : on prend une image propre et legere, on copie juste le programme compile dedans

Pourquoi 2 etapes ? Parce que les outils de compilation sont lourds et inutiles une fois que le programme est compile. C'est comme jeter les echafaudages apres avoir construit la maison.

### Etape 2 : La config Luanti (minetest.conf)

On dit au serveur :
- Comment il s'appelle
- Sur quel port il ecoute (30000)
- D'activer le endpoint `/metrics` pour que Prometheus puisse le surveiller

### Etape 3 : La config Prometheus (prometheus.yml)

On dit a Prometheus :
- Va chercher les stats de Luanti a l'adresse `luanti:30000` (le nom "luanti" fonctionne grace au reseau Docker interne, pas besoin d'IP)
- Fais-le toutes les 5 secondes

### Etape 4 : La config Grafana (provisioning)

On pre-configure Grafana pour qu'il sache :
- Ou trouver Prometheus (`http://prometheus:9090`)
- Quel dashboard afficher (un fichier JSON avec les graphiques)

Comme ca, quand Grafana demarre, tout est deja pret. Pas besoin de configurer a la main.

### Etape 5 : Le docker-compose.yml

C'est le chef qui organise tout en gros. Il dit :
- Lance Luanti (construit depuis le Dockerfile)
- Lance Prometheus (image officielle)
- Lance Grafana (image officielle)
- Lance Nginx (image officielle)
- Mets-les tous sur le meme reseau ("monitoring")
- Monte les fichiers de config dans chaque conteneur

### Etape 6 : La landing page (index.html)

Une page web simple avec :
- Les infos du serveur (IP, port)
- Comment rejoindre le serveur en 3 etapes
- Les liens vers Grafana et Prometheus

## Comment lancer

```bash
cd TP7
docker compose up --build -d
```

## Comment verifier que ca marche

```bash
# Voir si les 4 services tournent
docker compose ps

# Verifier les logs de Luanti
docker compose logs -f luanti
```

Puis ouvrir dans le navigateur :
- http://localhost:8080 (landing page)
- http://localhost:9090/targets (Prometheus - verifier que Luanti est UP)
- http://localhost:3000 (Grafana - login admin/admin)

## Comment arreter

```bash
docker compose down        # arrete tout
docker compose down -v     # arrete tout ET supprime les donnees
```

## Les fichiers du projet

```
TP7/
  Dockerfile                 -- Comment compiler Luanti
  docker-compose.yml         -- Comment lancer les 4 services ensemble
  minetest/
    minetest.conf            -- Config du serveur de jeu
  prometheus/
    prometheus.yml           -- Config de la surveillance
  grafana/
    dashboards/
      luanti-minimal.json    -- Les graphiques a afficher
    provisioning/
      datasources/
        datasource.yml       -- Dit a Grafana ou est Prometheus
      dashboards/
        dashboards.yml       -- Dit a Grafana ou sont les dashboards
  web/
    index.html               -- La page d'accueil du serveur
```
