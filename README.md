# Piscine SysAdmin — Day 03 : serveur Full Stack

Préparation d'un serveur Debian pour héberger une application web et sa base de données, en réutilisant le réseau du Day 02.

## Travail réalisé

- Installation d'une nouvelle VM Debian sans bureau, `vm-server`, raccordée au réseau privé derrière `vm-gateway`.
- Mise en place d'un accès SSH depuis l'hôte avec **ProxyJump**, puis d'un tunnel pour les tests web.
- Installation de **PHP, Composer, Symfony CLI, Node.js, curl et MariaDB**.
- Configuration d'**Apache2 sur le port 8080**.
- Import de la base fournie, création du compte SQL applicatif et vérification de ses privilèges et de l'accès distant depuis le laboratoire.
- Installation de **phpMyAdmin** et déploiement du frontend fourni dans `/var/www/frontend`.
- Diagnostic de l'exécution PHP et de l'accès HTTP, puis création de snapshots de validation.

## Vérifications et résultat

Tests des binaires, d'Apache, des connexions SQL, de phpMyAdmin et du frontend. La Moulinette Epitech a validé **6/6 achievements**.

**Outils :** Debian · VirtualBox · Bash · OpenSSH · Apache2 · PHP · Symfony CLI · Composer · Node.js · MariaDB · phpMyAdmin.

## À propos de ce dépôt

La configuration répond à un exercice en réseau privé ; elle ne constitue pas un modèle de déploiement en production. Ce dépôt est une synthèse : aucune VM, base exportée ou donnée d'authentification n'est publiée.

**Auteur :** Jean-Philippe Perrin.
