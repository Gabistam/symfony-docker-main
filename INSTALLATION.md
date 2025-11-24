# Guide d'installation - Projet Symfony Docker

Ce guide permet d'installer et configurer l'environnement de développement Symfony avec Docker et MySQL.

## Prérequis

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (v2.10+) installé et lancé
- Git Bash (Windows) ou Terminal (Mac)

---

## 1. Cloner le projet

```bash
git clone <url-du-repo>
cd symfony-docker-main
```

---

## 2. Construire et démarrer les conteneurs

```bash
# Construire les images Docker
docker compose build --pull --no-cache

# Démarrer les conteneurs
docker compose up -d
```

Attendre que le projet s'initialise (première fois uniquement, peut prendre quelques minutes).

---

## 3. Vérifier que tout fonctionne

```bash
# Vérifier que les conteneurs tournent
docker compose ps

# Accéder au projet
# Ouvrir dans le navigateur : https://localhost
# Accepter le certificat auto-signé
```

---

## 4. Configurer les alias (raccourcis)

Pour éviter de taper les longues commandes Docker, configurer des alias.

### Windows (Git Bash)

Ouvrir le fichier de configuration :

```bash
notepad ~/.bashrc
```

Ajouter ces lignes à la fin du fichier :

```bash
# Docker Compose
alias dc="docker compose"
alias dcup="docker compose up -d"
alias dcdown="docker compose down"
alias dclogs="docker compose logs -f"

# Entrer dans le conteneur
alias dcbash="docker compose exec php bash"

# Composer
alias composer="docker compose exec php composer"

# Symfony Console
alias sf="docker compose exec php bin/console"
```

Sauvegarder, fermer, puis recharger :

```bash
source ~/.bashrc
```

### Mac / Linux

Ouvrir le fichier de configuration :

```bash
nano ~/.zshrc
# ou
nano ~/.bashrc
```

Ajouter les mêmes alias que ci-dessus, sauvegarder (Ctrl+O, Ctrl+X), puis :

```bash
source ~/.zshrc
# ou
source ~/.bashrc
```

---

## 5. Installer les bundles Symfony de base

```bash
# Bundles principaux
composer require twig annotations form validator symfony/asset symfony/orm-pack symfony/security-bundle

# Bundles de développement
composer require symfony/maker-bundle symfony/debug-bundle symfony/web-profiler-bundle --dev
```

---

## 6. Base de données MySQL

Le projet est configuré avec MySQL 8. Les paramètres par défaut sont :

| Paramètre | Valeur |
|-----------|--------|
| Host | database |
| Port | 3306 |
| Database | symfoslam |
| User | root |
| Password | (vide) |

La base de données `symfoslam` est créée automatiquement au démarrage du conteneur.

### Créer les tables (après avoir créé des entités)

```bash
bin/console make:migration
bin/console doctrine:migrations:migrate
```

### Tester la connexion

```bash
bin/console dbal:run-sql "SELECT 1"
```

### Accéder à MySQL en ligne de commande

```bash
docker compose exec database mysql -u root symfoslam
```

---

## Commandes utiles

| Commande | Description |
|----------|-------------|
| `dcup` | Démarrer les conteneurs |
| `dcdown` | Arrêter les conteneurs |
| `dclogs` | Voir les logs en temps réel |
| `dcbash` | Entrer dans le conteneur PHP |
| `composer require <package>` | Installer un package |
| `sf <commande>` | Exécuter une commande Symfony |
| `sf list` | Lister toutes les commandes Symfony |
| `sf make:controller` | Créer un controller |
| `sf make:entity` | Créer une entité |
| `sf cache:clear` | Vider le cache |

---

## Commandes sans alias

Si les alias ne sont pas configurés, utiliser les commandes complètes :

```bash
# Démarrer
docker compose up -d

# Arrêter
docker compose down

# Entrer dans le conteneur
docker compose exec php bash

# Composer
docker compose exec php composer require <package>

# Symfony Console
docker compose exec php bin/console <commande>
```

---

## Structure du projet

```
symfony-docker-main/
├── compose.yaml            # Configuration Docker Compose (services php + database)
├── compose.override.yaml   # Override pour le développement
├── compose.prod.yaml       # Override pour la production
├── Dockerfile              # Image Docker PHP/FrankenPHP
├── frankenphp/             # Configuration serveur web
│   ├── Caddyfile           # Configuration Caddy
│   ├── docker-entrypoint.sh
│   └── conf.d/             # Configuration PHP
├── src/                    # Code source Symfony
├── templates/              # Templates Twig
├── config/                 # Configuration Symfony
└── public/                 # Fichiers publics (index.php)
```

---

## Configuration MySQL

Les fichiers suivants ont été configurés pour MySQL :

### compose.yaml
- `DATABASE_URL` pointe vers MySQL sur le port 3306
- Service `database` avec l'image `mysql:8`

### compose.override.yaml
- Expose le port 3306 pour le développement

### Dockerfile
- Extension `pdo_mysql` installée

---

## Dépannage

### Le conteneur ne démarre pas

```bash
docker compose logs php
docker compose logs database
```

### Erreur de connexion à la base de données

Vérifier que le conteneur MySQL est bien démarré :

```bash
docker compose ps
```

Attendre que MySQL soit prêt (peut prendre 30-60 secondes au premier démarrage).

### Reconstruire les images

```bash
docker compose down --remove-orphans
docker compose build --pull --no-cache
docker compose up -d
```

### Réinitialiser complètement (supprime les données)

```bash
docker compose down -v
docker compose build --pull --no-cache
docker compose up -d
```

### Vérifier la version de Symfony

```bash
sf --version
# ou
docker compose exec php bin/console --version
```

---

## Liens utiles

- [Documentation Symfony](https://symfony.com/doc/current/index.html)
- [Documentation Docker](https://docs.docker.com/)
- [FrankenPHP](https://frankenphp.dev/)
- [Documentation Doctrine](https://www.doctrine-project.org/projects/doctrine-orm/en/current/index.html)
