# 🏠 Biwaire Maison Visuelle Card v2.0.0

Une carte simple et purement visuelle, sans aucun réglage à faire. **Nouveau : le thème jour et nuit.**

![Aperçu](https://raw.githubusercontent.com/Biwaire/biwaire-maison-visuelle-card/main/images/apercu.png)

## 🌗 Nouveau : le thème jour

L'**image de la maison** passe en version **jour** quand le soleil est levé, puis repasse en version **nuit** ensuite ; l'interface (tuiles, Statistiques) reste toujours sombre. C'est automatique (via `sun.sun`), et tu peux forcer le jour ou la nuit avec l'option `theme` dans l'éditeur visuel.

![Le thème jour](https://raw.githubusercontent.com/Biwaire/biwaire-maison-visuelle-card/main/images/jour.png)

## 🔀 Nouveau : range les tuiles dans l'ordre que tu veux

Dans l'éditeur visuel, **glisse les tuiles sous la maison** pour les réordonner, ou décoche celles que tu ne veux pas voir. La tuile **Économies** a aussi sa photo.

## 💶 Nouveau : heures creuses / heures pleines

Renseigne ton prix heures pleines, ton prix heures creuses et **autant de plages d'heures creuses que tu veux** (par exemple `22:00-06:00` et `13:00-15:00`). La tuile **Tarif** affiche le prix d'achat du moment avec la mention **HC** ou **HP**, et les économies sont calculées avec le bon prix. Sans plages, rien ne change.

## 🧩 Nouveau : un guide pour créer les capteurs qui te manquent

Il manque une puissance ou une énergie ? Le README explique, exemples à copier-coller à l'appui, comment les fabriquer dans `configuration.yaml` : séparer un capteur réseau ou batterie signé, calculer la consommation, récupérer une température ou un niveau de batterie, et transformer des W en kWh avec une somme de Riemann.

## ✨ Au programme

- 🏠 Une maison avec ses **panneaux solaires**, ses **batteries** et le **réseau**
- 🚗 **Une ou deux voitures** (la voiture 2 en violet) avec leur niveau en % et une petite pastille des watts envoyés, cachées automatiquement si tu n'en as pas
- 🚿 Le **chauffe-eau** avec sa ou ses températures et une petite pastille des watts envoyés, caché automatiquement si tu n'en as pas
- 📊 Des **tuiles d'énergie du jour** sous la maison (économies, production, réseau, consommation, tarif, batterie, autoconsommation, autonomie)
- 📈 Une **page « Statistiques »** : jour, semaine, mois, année, avec aperçu, conso, solaire, batterie et réseau, courbes, barres, économies et CO₂ estimés

![Les tuiles et la page Statistiques](https://raw.githubusercontent.com/Biwaire/biwaire-maison-visuelle-card/main/images/rapport.png)

- 📊 La **consommation de la maison** en direct (calculée toute seule si tu n'as pas de capteur dédié)
- ✨ Des **flux animés** entre les éléments : la vitesse suit la puissance, la couleur indique le sens (soutirage, injection, charge, décharge)
- 🖥️ Un **plein écran** pour admirer la maison : bouton en haut à droite, et on en sort en touchant l'écran, avec la croix ✕, la touche Échap ou le bouton « retour » du téléphone
- 🔎 **Détection automatique** de tes capteurs : laisse-la faire, puis corrige les capteurs faux dans l'éditeur visuel ou en YAML
- 🧭 Le **sens du réseau et des batteries se corrige tout seul** si ton capteur est dans l'autre sens
- 🎛️ **Éditeur visuel** : les champs te proposent tes entités pendant que tu tapes
- 🖼️ **12 images** intégrées (6 de nuit, 6 de jour : 0, 1 ou 2 voitures, avec ou sans chauffe-eau), rien d'autre à installer
- 🌍 Textes en français et en anglais

## 📦 Installation

- **Home Assistant 2026.11 ou plus récent** : Paramètres → Marketplace → Ajouter depuis un lien → `https://github.com/Biwaire/biwaire-maison-visuelle-card`
- **Home Assistant 2026.10 ou plus ancien** : via HACS, en dépôt personnalisé (type Tableau de bord)

## 👥 Rejoins le groupe

Une question, une idée, envie de montrer ton tableau de bord ? Rejoins le groupe Facebook **Cartes Home Assistant et entraide Biwaire & Tazzdel** : https://www.facebook.com/share/g/1CZotd3ZxV/

🔄 Après la mise à jour, vide le cache du navigateur (Ctrl + F5) ou de l'application Home Assistant.
