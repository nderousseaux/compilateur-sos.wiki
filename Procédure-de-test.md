# Type de tests
Les tests sont décrit dans le dossier `/tests` à la racine du projet.
Il existe trois type de tests :
- Des tests "assembleur-only"
- Des tests "positive-sos"
- Des tests "negative-sos"

## Tests assembleur-only
On y retrouve un fichier `in.asm` contenant le code assembleur, ainsi qu'un fichier `out.txt` contenant la sortie attendue.
Le test assembleur-only exécutera le code et comparera la sortie à la sortie attendue. Si les sorties sont identiques, le test passe.

## Tests positive-sos
On y retrouve un fichier `in.sos` contenant le code sos, ainsi qu'un fichier `out.txt` contenant la sortie attendue.
Le test positive-sos compilera le code sos, l'exécutera, puis comparera la sortie avec la sortie attendue. Si les sorties sont identiques, le test passe.

## Tests negative-sos
On y retrouve un fichier `in-err.sos`, contenant un code sos syntaxiquement faux.
Le test negative-sos tentera de compiler le code sos. Si le programme échoue, le test passe.

# Structure du dossier tests

La structure du dossier test se présente ainsi :
```
|- tests
|- |- 1-Fonctionnalite
|- |- |- 1-test
|- |- |- 2-test
|- |- |- 3-test
|- |- 2-Fonctionnalite
|- |- |- 1-test
|- |- |- 2-test
|- |- |- 3-test
```
On retrouvera ainsi un dossier contenant une catégorie de test, et un sous-dossier par test.
Par convention, un dossier `x-test-err` contient un test negative-sos.

On pourra retrouver un trace de tous les tests du précédent lancement dans le fichier `tests.log`

# Lancement des tests 
```bash
#Lancer les tests
test.sh

#Lancer des tests spécifiques
test.sh [test-name] [test-name] ...
```

# Créer des tests
Pour créer un test il suffit de créer le dossier correspondant et de mettre les fichiers à l'intérieur. (`in.asm` et `out.txt` pour un test assembleur, `in.sos` et `out.txt` pour un test sos et `in-err.sos` pour un test negative-sos).

## Règles
Pour créer les dossiers et sous-dossiers de tests, certaines règles sont à respecter :
- Une catégorie de test par fonctionnalité
- Nommer les dossiers ou sous-dossiers de la manière la plus concise possible, pour des raisons d'affichage.
- Respecter le format `num-fonctionnalite` ou `num-test`.
- Créer un maximum de test par fonctionnalité : il faut tester tous les cas de figure et surtout tout les cas d'erreurs, les test negative-sos doivent être nombreux.