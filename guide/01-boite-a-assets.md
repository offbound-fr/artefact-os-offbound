# Étape 1 : la boîte à assets

Un bel artefact utilise les vraies images du client : son logo, ses couleurs, ses photos. Cette étape vérifie que la boîte existe et qu'elle est remplie, ou la crée.

## Où elle vit

`Cerveau-IA/ressources/` dans les Documents du client (Mac : `~/Documents/Cerveau-IA/ressources/`, Windows : `<Documents>\Cerveau-IA\ressources\`). C'est le dossier du module Setup IA. Si le client n'a pas fait Setup IA, tu crées seulement les deux sous-dossiers ci-dessous.

```
Cerveau-IA/ressources/
  marque/    logo (PNG fond transparent si possible) + charte.md
  photos/    un sous-dossier par client ou projet + INDEX.md
```

## Ce que tu fais

1. **Vérifie ce qui existe.**
   - Mac : `ls -R ~/Documents/Cerveau-IA/ressources 2>&1`
   - Windows : `Get-ChildItem -Recurse "<Documents>\Cerveau-IA\ressources"`
   - Si `marque/charte.md` et `photos/INDEX.md` existent, lis-les : ne repose aucune question déjà réglée.
2. **Demande l'accord**, puis crée ce qui manque.
   - Mac : `mkdir -p ~/Documents/Cerveau-IA/ressources/marque ~/Documents/Cerveau-IA/ressources/photos`
   - Windows : `New-Item -ItemType Directory -Force "<Documents>\Cerveau-IA\ressources\marque","<Documents>\Cerveau-IA\ressources\photos"`
3. **La charte.** Si `marque/charte.md` manque, copie `modeles/charte.md` dedans, puis remplis-le avec le client, une question à la fois : couleur principale (code si possible), couleur secondaire, fond, texte, police des titres, police du texte, noms des fichiers de logo, tutoiement ou vouvoiement de ses clients, trois mots sur son style, mots à éviter. S'il ne connaît pas un code de couleur, demande-lui l'adresse de son site : lis-le sur le site (public) et fais-lui confirmer.
4. **Le logo.** Demande-lui de glisser son logo dans `marque/` (PNG fond transparent si possible, sinon ce qu'il a). Vérifie que le fichier est là. Si le client n'a pas de logo, note « pas de logo : son nom écrit en lettres » dans `charte.md`.
5. **Les photos.** Si `photos/INDEX.md` manque, copie `modeles/photos-INDEX.md` dedans. Demande 5 à 10 photos pour commencer : lui, son équipe, ses réalisations, un sous-dossier par client ou projet (`photos/client-dupont/`). Renomme chaque photo avec un nom qui dit ce qu'on voit (`portrait-bureau.jpg`), après son accord, puis une ligne par photo dans `INDEX.md` : fichier, ce qu'on voit, où l'utiliser, accord (oui ou non).
6. **L'accord des personnes.** Pour chaque photo où quelqu'un est reconnaissable, demande si la personne a donné son accord pour une page partagée. `non` ou `je ne sais pas` : la photo n'est jamais utilisée.
7. **Un client sans photo** est possible : note-le dans `progression.md`, les artefacts se feront sans photo.

## Preuve à montrer

- La liste des fichiers de `marque/` et de `photos/` (commande du point 1, relancée).
- Le contenu de `charte.md`.
- Pas de crochet restant dans `charte.md` :
  - Mac : `grep -c '\[' ~/Documents/Cerveau-IA/ressources/marque/charte.md` (réponse attendue : 0)
  - Windows : `(Select-String -Path "<Documents>\Cerveau-IA\ressources\marque\charte.md" -Pattern '\[').Count`

## Validée quand

- `charte.md` est rempli : couleurs (au moins principale, fond, texte), polices, ton, logo ou mention « pas de logo ».
- Le fichier de logo est dans `marque/` (ou la mention « pas de logo » est écrite).
- Chaque photo présente a sa ligne dans `INDEX.md`, avec la colonne « accord » remplie (ou le client a dit qu'il n'a pas de photo).
- Le client a dit oui.

Mets à jour `progression.md` : étape 1 validée, avec la date et le chemin de la boîte. Annonce l'étape 2.
