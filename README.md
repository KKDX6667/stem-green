# STEM-GREEN – serre connectée (projet 16)

Jumeau numérique d'une serre pilotée par une carte **ESP32-C6** : scène 3D, mesures, sorties, prévisions, autodiagnostic, bilan énergie et eau, journal de culture, options et caractéristiques de la carte. Interface en français, anglais et vietnamien.

**Site : https://kkdx6667.github.io/stem-green/**

## Deux modes

- **Simulation** (par défaut) : un modèle de serre calcule les mesures, et la logique de commande reprend celle du firmware 2.0 (`control.cpp`, `climate.cpp`, `safety.cpp`).
- **En direct** : le site affiche les vraies mesures d'une carte STEM-GREEN, en **lecture seule**.
  - Bouton **En direct** en haut de la page, puis saisie de l'identifiant à 4 caractères affiché sur l'écran de la carte (« ID 1A2B »).
  - Lien direct à partager : `https://kkdx6667.github.io/stem-green/?serre=1A2B`

## Comment les données arrivent

```
Carte ESP32-C6 --MQTT (TCP 1883)--> broker.hivemq.com --MQTT sur WebSocket (wss 8884)--> navigateur
```

- La carte publie toutes les 30 s sur le sujet `stemgreen/<ID>/etat` (voir `net.cpp`, fonction `buildState(true)`).
- La page s'abonne à `stemgreen/+/etat` avec un petit client MQTT 3.1.1 écrit à la main (même principe que celui du firmware), sans bibliothèque.
- Exemple de message :

```json
{"id":"1A2B","fw":"2.0.0","mode":"AUTO","time":"14:05","airT":23.4,"airH":63,"lux":18250,"soil":41,
 "waterT":17.2,"soilT":16.4,"tank":true,"leak":false,"vpd":1.06,"dli":7.84,"warn":null,"out":[0,35,0,40,0,0]}
```

`out` donne les sorties en % : pompe, ventilateur, électrovanne, lampe, AUX 1, AUX 2.

## À savoir

- Le serveur MQTT de test est **public** : tout le monde peut lire les messages. Ils ne contiennent que des mesures de serre. La carte ne fait que publier et n'accepte **aucune commande** par MQTT.
- Le journal de culture et les options ajoutées restent dans le navigateur de chaque visiteur.
- L'analyse photo par IA ne fonctionne que dans la version hébergée sur Claude. Ici, une analyse automatique basée sur les capteurs la remplace.

BTS CIEL ER · Franco-Vietnam FutureTech Nexus 2026-2027
