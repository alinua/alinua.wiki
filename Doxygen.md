# Doxygen

## Génération de la documentation

La génération de la configuration basique est réalisé via:

```
doxygen -g <project_name>
```

Après cette commande, on se retrouve avec un <project_name>.conf

Ensuite, pour générer la documentation, il suffit de lancer la commande:

```
doxygen <project_name>.conf
```

La documentation sera généré dans le dossier spécifié dans la variable *OUTPUT*.

> Le paquet _doc2txt_ est nécessaire pour générer les graphes.

## Modifications utiles sur la configuration

```
# Options relatives au projet
PROJECT_NAME           = "Nom du projet"
PROJECT_BRIEF          = "Description du projet"
PROJECT_NUMBER         = 0.1

# Options concernant la documentation générée
OUTPUT_DIRECTORY       = docs/
OUTPUT_LANGUAGE        = French

# Optimisation pour Java
JAVADOC_AUTOBRIEF      = YES
OPTIMIZE_OUTPUT_JAVA   = YES

# Données à extraire des DocStrings
EXTRACT_ALL            = YES
EXTRACT_STATIC         = YES

# Données à analyser
INPUT                  = src/
RECURSIVE              = YES
INLINE_SOURCES         = YES

# Génération de documentation
GENERATE_LATEX         = NO
```