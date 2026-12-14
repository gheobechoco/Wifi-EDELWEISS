# Wifi-EDELWEISS

Page d'accueil Wi-Fi : le visiteur scanne un QR code, répond (ou non) au questionnaire, puis obtient le nom du réseau et le mot de passe.

## Réglages

Tout se règle dans le bloc `CONFIG` en haut du script de `index.html` : nom du réseau, mot de passe, lien du Google Form.

## Retour automatique après le Google Form

Dans Google Forms : **Paramètres → Présentation → Message de confirmation**, écrire par exemple :

> Merci ! Touchez ce lien pour obtenir le Wi-Fi : https://gheobechoco.github.io/Wifi-EDELWEISS/#merci

## Mise en ligne

Dépôt GitHub → **Settings → Pages** → Source : *Deploy from a branch*, branche `main`, dossier `/ (root)`.
Adresse de la page : https://gheobechoco.github.io/Wifi-EDELWEISS/ (c'est elle qu'il faut mettre dans le QR code).
