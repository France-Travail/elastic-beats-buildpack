# Elastic Beats Buildpack

Buildpack Scalingo qui installe un Beat d'Elastic (Heartbeat, Filebeat, Metricbeat…) depuis l'archive officielle
d'Elastic, à la version donnée par une variable d'environnement : changer de version ne demande pas de commit,
seulement un redéploiement.

L'archive est téléchargée depuis `artifacts.elastic.co`, puis vérifiée par sa somme SHA-512 publiée à côté : une archive
dont la somme ne correspond pas n'est pas installée.

## Variables d'environnement

Lues à la construction de l'app.

| Variable               | Rôle                                                                                       | Exemple     |
|------------------------|---------------------------------------------------------------------------------------------|-------------|
| `ELASTIC_BEAT_TOOLS`    | Beat à installer, ou liste séparée par des virgules, en minuscules                          | `heartbeat` ou `heartbeat,metricbeat` |
| `ELASTIC_BEAT_VERSION` | Version de tous les Beats installés, alignée sur la stack Elastic                          | `9.4.9`     |

L'archive est
`https://artifacts.elastic.co/downloads/beats/<beat>/<beat>-<version>-linux-<architecture>.tar.gz`, le même chemin pour
tous les Beats. L'architecture est celle de la machine de construction, qui est aussi celle de l'app (`uname -m`) :
`x86_64` ou `arm64`, les deux seules qu'Elastic publie pour Linux ; une autre fait échouer la construction.

## Ce qui est installé

Pour chaque Beat de la liste :

- le contenu de son archive dans `/app/<beat>` ;
- un lanceur `/app/bin/<beat>`, qui démarre le Beat avec ses dossiers sur l'app : configuration dans `/app`, données et
  logs dans `/app/.<beat>/`. Il accepte les arguments du Beat :

```bash
./bin/heartbeat -e -c heartbeat.yml
./bin/heartbeat setup --index-management -c heartbeat.yml
```

Chaque Beat a ses propres dossiers de données et de logs : plusieurs Beats tournent dans le même conteneur, chacun
lancé avec son fichier de configuration, par exemple :

```bash
./bin/metricbeat -e -c metricbeat.yml &
exec ./bin/heartbeat -e -c heartbeat.yml
```

## Utilisation

Dans le `.buildpacks` de l'app, avant le buildpack qui démarre l'app :

```
https://github.com/France-Travail/elastic-beats-buildpack
```

Puis :

```bash
scalingo --app <app> env-set ELASTIC_BEAT_TOOLS=heartbeat ELASTIC_BEAT_VERSION=9.4.9
# plusieurs Beats : ELASTIC_BEAT_TOOLS=heartbeat,metricbeat
```
