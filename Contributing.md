# Manuel de contribution au projet Alinua

## Réaliser un Fork du projet

Pour travailler efficacement avec le projet, il est nécessaire de réaliser un
fork du projet. Pour se faire, connectez avec votre compte (en créer un si
nécessaire), puis d'appuyer sur le bouton **Fork**, situez en haut à droite de
la page du projet [Alinua](https://github.com/alinua/alinua).

## Réaliser un Pull Request

Les modifications apportées dans votre **Fork** n'impacte que celui-ci. Pour
pouvoir les intégrer dans le dépôt principal, il est nécessaire de réaliser une
demande de **Pull Request**.

Une fois vos modifications envoyées sur votre dépôt personnel, il vous suffit de
vous rendre sur la page du projet et de sélectionner l'onglet _Pull Request_.

→ [Lien direct](https://github.com/alinua/alinua/compare)

La comparaison est réalisée entre le dépôt principal et votre dépôt personnel,
donc n'oubliez pas de cliquer sur le lien « Compare across fork » et de
sélectionner votre dépôt personnel.

Une fois la demande réalisée, un membre de l'équipe de modération vérifiera
celui-ci et l'acceptera si celui est conforme.

## Mettre à jour votre Fork

Dés lors qu'un **Pull Request** à été accepté, des changements ont lieu au
niveau du dépôt principal. Assurez-vous d'être toujours à jour pour ne pas
travailler avec une version du projet obsolète.

Pour réaliser la mise à jour de votre dépôt personnel, ouvrez un terminal et
déplacez-vous à la racine de votre projet pour y effectuer la commande suivante:

```
git remote add upstream https://github.com/alinua/alinua
```

Cette commande va vous permettre d'ajouter un dépôt de source à votre projet (en
l'occurrence, celui du dépôt principal). Il n'est pas nécessaire de la répéter
à chaque fois que vous voudrez mettre à jour votre dépôt.

Il vous suffit ensuite de faire la commande suivante pour mettre à jour votre
dépôt (le nom de branche étant facultatif):

```
git pull [nom_branche]
```

Il est aussi possible de télécharger directement les sources depuis le dépôt
Alinua via (le nom de branche est **obligatoire** dans ce cas):

```
git pull upstream <nom_branche>
```

## Test avec JUnit

Afin de s'assurer une stabilité du dépôt, il est nécessaire de réaliser des tests. Pour cela, le framework JUnit sera utilisé : se référer au [document afférent](https://alinua.slack.com/messages/C43SD4X1P/).

## Documentation du code source

La documentation du code source est une étape importante. Elle sera même une
raison de refus d'un **Pull Request**. Les fonctions de tests doivent être également documentées.

La syntaxe utilisée pour la documentation est la **JavaDoc**. Assurez-vous de
respecter la syntaxe afin que la génération de la documentation soit facilitée.

**Vous devez IMPERATIVEMENT documenter le tag @author afin de pouvoir vous adresser un éventuel retour**

→ [Documentation d'Oracle](http://www.oracle.com/technetwork/java/javase/documentation/index-137868.html)

## Nomenclature de langage

Afin d'assurer une homogénéité du code source, il va être nécessaire d'utiliser une syntaxe commune.

### Tabulations

Les tabulations seront représentées par une succession de **4 espaces**. Les éditeurs de texte et IDE modernes sont capables de convertir facilement les tabulations en espaces.

### Accolades

Les accolades seront placées de la manière suivante:

```
public function {

}
```