# Wifi-EDELWEISS

Page d'accueil Wi-Fi : le visiteur scanne un QR code, répond (ou non) au questionnaire, puis obtient le nom du réseau et le mot de passe.

## Réglages

Tout se règle dans le bloc `CONFIG` en haut du script de `index.html` : nom du réseau, mot de passe, lien du Google Form.

## Retour automatique après le Google Form

Dans Google Forms : **Paramètres → Présentation → Message de confirmation**, écrire par exemple :

> Merci ! Touchez ce lien pour obtenir le Wi-Fi : https://wifi-edelweiss.vercel.app/#merci

## Mise en ligne

Page hébergée sur Vercel : https://wifi-edelweiss.vercel.app/ (c'est elle qu'il faut mettre dans le QR code).

Pour que chaque modification sur GitHub se mette en ligne automatiquement, relier ce dépôt au projet Vercel « wifi-edelweiss » (Vercel → projet → Settings → Git).
