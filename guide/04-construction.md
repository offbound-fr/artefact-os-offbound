# Étape 4 : la construction

La page, faite d'après le modèle, avec les assets du client ou ceux du prospect.

## Ce que tu fais

1. **Relis** `brief.md` et le modèle choisi dans `modeles/artefacts/`.
2. **Choisis le style.**
   - Proposition, devis, audit : aux couleurs et au logo du **prospect** s'il en a (relevés à l'étape 2), avec la mention du client en pied. Sans logo du prospect, son nom en lettres.
   - Calculateur, page ressource : aux couleurs du **client** (`charte.md`).
   - Jamais de faux logo, jamais d'image inventée ou tirée d'une banque d'images présentée comme réelle. Photos du client : seulement celles marquées « oui » dans `INDEX.md`.
3. **Construis une seule page HTML**, enregistrée dans le dossier de l'artefact : `artefacts/AAAA-MM-JJ-nom/page.html`.
   - Lisible sur téléphone d'abord (une colonne, texte à 16 px minimum, boutons faciles à toucher), puis sur ordinateur.
   - Polices : celles de la charte via Google Fonts, sinon les polices du système. Pas d'autre ressource externe.
   - Images : intégrées dans le fichier, réduites à moins de 300 Ko chacune, pour que la page s'affiche chez le destinataire. Pas de chemin vers un fichier de l'ordinateur du client.
   - Le bouton de prochaine étape pointe vers le lien du brief.
4. **Respecte la structure du modèle** et ses règles. Tu peux resserrer, tu n'ajoutes aucune section qui demande une information absente du brief.
5. **Teste.** Ouvre la page, regarde-la en largeur téléphone (environ 390 px) et en largeur ordinateur. Pour un calculateur, lance les cas de test du modèle, y compris ceux qui doivent échouer (champ vide, zéro, valeur négative).
6. **Montre la page au client** et applique ses retours, un par un. Reprends l'étape 5 après chaque retour qui change un texte ou un chiffre.

## Preuve à montrer

- Le chemin de `page.html` et son aperçu (capture ou ouverture de la page).
- Pour un calculateur : les cas de test et les résultats obtenus.

## Validée quand

- `page.html` existe, s'ouvre sans erreur, et suit le modèle.
- La page est lisible sur téléphone.
- Le client l'a vue et dit que la forme lui convient (le fond est relu à l'étape suivante).

Mets à jour `progression.md` : étape 4 validée. Annonce l'étape 5.
