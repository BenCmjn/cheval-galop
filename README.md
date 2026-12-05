# Cheval Galop

Page web qui transforme un téléphone fixé sous un cheval à bascule en générateur de bruits de sabots.

- Gyroscope du téléphone → détection de chaque balancement
- Lent : trot · Rapide (au-delà du seuil réglable) : galop
- Sons : boucles enregistrées (`sounds/`), lues en Web Audio. Vitesse de lecture ±15 % selon la vitesse du balancement, fondu enchaîné trot ↔ galop, volume qui suit l'amplitude
- Bouton « Son » pour revenir aux sabots synthétisés (comparaison)
- Écran maintenu allumé (Wake Lock)

Doit être servi en HTTPS (Netlify) pour accéder aux capteurs. Sur iPhone, appuyer sur le gros bouton (OFF → ON) et autoriser l'accès aux mouvements.

## Crédits sons

Bruitages « cheval au trot » et « cheval qui galope » de Soundz Paradize (YouTube), licence Creative Commons Attribution.

Chaque mp3 contient sa boucle 3 fois : la page boucle sur la copie du milieu, ce qui rend la jonction indépendante du blanc ajouté par l'encodeur mp3.

## Crédit icône

Cheval issu de Noto Emoji (Google), licence Apache 2.0.
