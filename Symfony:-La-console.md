

Symfony vous propose des commandes pour générer du code ou faire des actions.

>     Certains d'entre vous devront faire précéder les commandes par le mot php

###Générer un bundle

`bin/console generate:bundle`

###Créer une base de données

`bin/console doctrine:database:create`

### Mettre à jour la base de données d'après les entités du projet

`bin/console doctrine:schema:udpdate`

### Générer une entité

`bin/console doctrine:generate:entity`

### Mettre à jour une entité

`bin/console doctrine:generate:entities NomDuBundle:Entity`

_remplacer NomDuBundle par le nom de votre bundle et Entity par le nom de votre entité_
### Générer un type de formulaire pour une entité

`bin/console doctrine:generate:form NomDuBundle:Entity`

_remplacer NomDuBundle par le nom de votre bundle et Entity par le nom de votre entité_
### Vérifier la validité d'un schéma Doctrine

`bin/console doctrine:schema:validate`

### Générer un controller

`bin/console generate:controller`

### Vider le cache

`bin/console cache:clear`

