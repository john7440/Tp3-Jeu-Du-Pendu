# Jeu du pendu en Java

Jeu en console : devinez lettre par lettre un mot choisi dans une liste, avec dix erreurs autorisées.

## Lancer le jeu

Avec un JDK, depuis la racine du dépôt :

```bash
javac -encoding UTF-8 -d out src/fr/ex/tp3/Main.java
java -cp out fr.ex.tp3.Main
```

## Règles

- Saisissez une lettre à la fois. Une lettre correcte révèle toutes ses occurrences.
- Une nouvelle lettre absente du mot retire un essai. Une saisie invalide ou une lettre déjà proposée ne retire pas d’essai.
- Vous gagnez si toutes les lettres sont révélées avant la dernière erreur. En cas de défaite, le programme affiche le mot.

Le jeu tient dans [`Main.java`](src/fr/ex/tp3/Main.java) et utilise uniquement la bibliothèque standard Java.
