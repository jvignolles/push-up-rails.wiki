# 1. Créer une application Heroku

## 1.1. Prérequis

Prérequis en local :
* bundler 1.2.0 minimum
* ruby 1.9.3 minimum : on est sur ruby 2.1.2

Prérequis du projet :
* un dépôt Github < 600Mo (fair use) : on devrait être à ~10Mo
* un slug < 300Mo : on devrait être à ~50Mo

## 1.2. Créer un compte sur Heroku

https://www.heroku.com/home

## 1.3. Ajouter une carte de crédit

Depuis votre profil :
https://dashboard.heroku.com/account

Les raisons sont simples, sans carte de crédit :
* vous êtes limité à 5 apps (vs. 100)
* vous êtes limité à 2 plugins (même gratuits) : postgresql:dev et pgbackups:plus

Votre carte ne sera pas débitée tant que vous ne demanderez pas un plugin payant ou que vous ne dépassez pas le temps mensuel offerts en dyno (en gros, restez à un dyno).

## 1.4. Créer une nouvelle application

(Je l’appellerai "pamela" pour la suite)

https://dashboard.heroku.com/apps

## 1.5. Configurer cette application

Menu "Settings" :
* spécifier le(s) nom(s) de domaine (vous aurez de toute façon http://pamela.herokuapp.com)

Note : pour éviter le contenu dupliqué sur les SERP (Google & cp), je recommande d’activer une redirection en rails vers un unique nom de domaine (cf. app/controllers/application_controller.rb#check_host).

## 1.6. Installer Heroku Toolbelt

L’installer sur votre poste de développement. C'est un package de ~21Mo qui permet d'avoir le client Heroku en ligne de commande (`$ heroku …`).

```
$ brew install heroku-toolbelt
```

## 1.7. S’identifier en local

Cela ajoutera votre clé publique à votre compte Heroku :

```
$ heroku login
```

## 1.8. Configurer votre dépôt Github

```
$ heroku git:remote -a pamela
```

## 1.9. Ajouter l’add-on MySQL

Pour MySQL, il faut ajouter un add-on au projet. `cleardb` est le nom de l’addon, `ignite` est le nom du plan gratuit :

```
$ heroku addons:create cleardb:ignite
Adding cleardb:ignite on pamela... done, v3 (free)
Use `heroku addons:docs cleardb` to view documentation.

$ heroku config | grep CLEARDB_DATABASE_URL
CLEARDB_DATABASE_URL: mysql://b3d2b…7?reconnect=true
```

Copier l’URL, et remplacer le début par `mysql2://…` :

```
$ heroku config:set DATABASE_URL='mysql2://b3d2b…7?reconnect=true'
Setting config vars and restarting pamela... done, v4
DATABASE_URL: mysql2://b3d2b…7?reconnect=true
```

Note : le plan `ignite` est limité à 5MB. Cela compte les tables et les indexes mêmes vides. Comptez 1.5MB rien que pour le bootstrap. Si vous comptez faire croître votre base de données, vous passerez rapidement sur l’offre payante à $9.99/mois pour 1GB.

Tout est prêt pour que vous réalisiez votre premier déploiement.


# 2. Premier déploiement sur Heroku

## 2.1. Charger les variables d’environnement

```
$ figaro heroku:set -e production
```

## 2.2. Pousser le 1er déploiement

```
$ git push heroku master
```

## 2.3. Peupler la base de données

```
$ heroku run rake db:schema:load
$ heroku run rake db:seed
```

Note, vous pouvez aussi choisir les seeds que vous souhaitez lancer (séparez les noms par des virgules `,`, ces noms sont ceux des fichiers dans `/db/seeds/*` dans le préfix numérique) :

```
$ heroku run rake db:seed SEED=configuration
$ heroku run rake db:seed SEED=configuration,admins
$ heroku run rake db:seed SEED=configuration,countries,admins
```

# 3. Déploiements sur Heroku

## 3.1. Charger les variables d’environnement

```
$ figaro heroku:set -e production
```

## 3.2. Pousser le déploiement

```
$ git push heroku master
```

## 3.3. Lancer les migrations

Tâche optionelle :

```
$ heroku run rake db:migrate
$ heroku restart
```

Le `restart` n’est nécessaire que si le dyno a été lancé. C’est à dire : si une requête a eu lieu entre le déploiement et la fin des migrations. Si vous avez pas mal de visites ou si vous avez configuré Newrelic pour faire un ping HTTP, mieux vaut lancer le `restart`.

## 3.4. Heroku cheat-sheet

Les commandes relatives à Heroku, à connaître par cœur :

```
$ git push heroku master
$ heroku logs -t
$ heroku run rails c
$ heroku run rake db:migrate
$ heroku restart
$ heroku config
$ figaro heroku:set -e production
```

## 3.5. Heroku Cleardb

Pour agir sur la base de données de production, il suffit d’utiliser les accès listés par :

```
$ heroku config | grep CLEARDB_DATABASE_URL
CLEARDB_DATABASE_URL:  mysql://bXXXXXXXXXXXX7:8XXXXXX1@eu-cdbr-west-01.cleardb.com/heroku_6XXXXXXXXXXXXX3?reconnect=true
```

Vous pouvez également retrouver ces accès via l’administration du plugin sur Heroku.

Je vous donne un alias utile pour récupérer un dump de la production :

```
$ alias hdump='heroku config | grep CLEARDB_DATABASE_URL | `sed "s/^.*\/\/\(.*\):\(.*\)@\(.*\)\/\(.*\)\?.*$/mysqldump --user=\1 --password=\2 --host=\3 \4/"`'
```

Exemple d’utilisation :

```
$ hdump > mydump.sql
```