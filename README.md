# MonOBD

Application Android de diagnostic automobile via la prise **OBD-II** (EOBD en Europe), avec un adaptateur **ELM327 Bluetooth**. Interface Material Design 3 épurée, pensée pour être comprise par tous.

> ⚠️ **Projet en développement (v0.3).** Le code n'a pas encore été validé sur un véhicule réel. Utilisez-le à vos risques et ne manipulez jamais l'application en conduisant.

## Fonctionnalités

- Connexion à un adaptateur ELM327 en Bluetooth classique (profil série SPP)
- Lecture des codes défaut mémorisés et en attente, avec une explication en français pour les codes courants (ratés d'allumage, FAP, EGR, catalyseur…)
- Effacement des codes, avec confirmation et avertissement
- Données en direct : régime, vitesse, température du liquide de refroidissement, température et pression d'admission, charge moteur, tension du calculateur
- Mode démo pour essayer l'application sans véhicule
- Réglages : thème Auto / Clair / Sombre, **couleur de l'application** (8 choix), vitesse d'actualisation, écran toujours allumé
- Onglets en capsule : Accueil, Défauts, Direct, Réglages
- Écran « À propos »

## Prérequis

- Android 8.0 ou plus (API 26)
- Un adaptateur ELM327 Bluetooth, de préférence de qualité (les clones bon marché sont parfois instables)
- Un véhicule équipé d'une prise OBD-II (essence depuis 2001, diesel depuis 2004 en Europe)

## Installation

1. Cloner le dépôt puis l'ouvrir avec **Android Studio** (le projet se synchronise tout seul).
2. Activer le débogage USB sur le téléphone et le brancher.
3. Cliquer sur **Run**.

## Utilisation

1. Brancher l'adaptateur sur la prise OBD-II (souvent sous le volant) et mettre le contact.
2. Associer l'adaptateur dans les réglages Bluetooth d'Android (code fréquent : `1234` ou `0000`).
3. Dans MonOBD : **Accueil → Connecter mon véhicule**, puis choisir l'adaptateur.
4. Utiliser les onglets **Défauts** et **Direct**.

Pour tester sans véhicule : **Accueil → Essayer sans véhicule (démo)**.

## Structure du projet

```
app/src/main/java/fr/monobd/
├── MainActivity.kt    Interface et réglages
├── Session.kt         Connexion partagée, un seul fil d'échange
├── Liaison.kt         Bluetooth ELM327 et simulateur (démo)
├── Elm327.kt          Initialisation, codes défaut, mesures
├── Decodeur.kt        Décodage des réponses (CAN multi-trames inclus)
├── Mesure.kt          Liste des données en direct
└── Descriptions.kt    Explications des codes défaut
```

Le décodeur est testé indépendamment (`app/src/test`). Pour ajouter une donnée en direct, ajoutez une ligne dans `Mesure.kt`. Pour ajouter une description de code, une ligne dans `Descriptions.kt`.

## Limites actuelles

- Bluetooth classique uniquement (pas de Bluetooth LE, Wi-Fi ni USB)
- OBD-II standard : pas de commandes propres aux constructeurs
- Pas de régénération FAP ni de lecture de l'ABS, des airbags ou de la boîte automatique
- Descriptions disponibles pour une vingtaine de codes seulement
- Cas non géré : plusieurs calculateurs répondant en même temps en multi-trames

## Feuille de route

- [ ] Descriptions complètes des codes défaut en français
- [ ] Historique et export des relevés
- [ ] Surveillance du FAP (taux de suies, températures, régénération en cours), module par constructeur
- [ ] Prise en charge du Bluetooth LE et du Wi-Fi
- [ ] Icône assortie à la couleur choisie
- [ ] Régénération forcée du FAP, uniquement sur les moteurs validés et avec la procédure constructeur

## Avertissements

- Effacer les codes défaut **ne répare pas la panne** et réinitialise les contrôles antipollution : à éviter juste avant un contrôle technique.
- Un code défaut indique où chercher, pas forcément quelle pièce changer.
- Les fonctions de régénération du FAP, si elles sont ajoutées, comportent des risques réels (échappement à plus de 600 °C, incendie, dommages moteur). Elles ne sont à utiliser qu'à l'extérieur et selon la procédure du constructeur.
- Les auteurs déclinent toute responsabilité en cas de dommage.

## Licence

Code distribué sous licence [MIT](LICENSE).

L'image de l'écran « À propos » n'est pas couverte par cette licence : elle appartient à son auteur et ne doit pas être redistribuée sans son accord.
