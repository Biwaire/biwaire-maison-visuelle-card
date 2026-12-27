# 🏠 Biwaire Maison Visuelle Card

Une carte **simple et purement visuelle** pour Home Assistant : une maison avec ses panneaux solaires, une ou deux voitures, le chauffe-eau, les batteries et le réseau. **Rien à régler** : la carte affiche les puissances en direct et anime les flux d'énergie entre les éléments.

![Aperçu de la carte](images/apercu.png)

## ✨ Ce que fait la carte

- 🏠 **Maison** : consommation en direct (calculée automatiquement si tu n'as pas de capteur dédié)
- ☀️ **Solaire** : production en direct, flux animé vers la maison
- ⚡ **Réseau** : soutirage ou injection, avec le bon sens de circulation
- 🔋 **Batteries** : niveau en %, puissance et sens (charge / décharge)
- 🚗 **Une ou deux voitures** : niveau en % et, dans une petite pastille à part, les watts envoyés pour la recharge, **cachées automatiquement si tu n'en as pas**
- 🚿 **Chauffe-eau** : température(s) et, dans une petite pastille à part, les watts envoyés, **caché automatiquement si tu n'en as pas**
- ✨ Flux animés dont la vitesse suit la puissance
- 🖥️ **Plein écran** : un bouton en haut à droite de la carte ; pour en sortir, touche l'écran, la croix ✕, la touche Échap ou le bouton « retour » du téléphone
- 🧭 **Sens corrigé automatiquement** : si ton capteur réseau ou batteries est dans l'autre sens, la carte le repère grâce au bilan de la maison
- 🖼️ Images intégrées dans le fichier : il suffit de copier le `.js`
- 🌍 Textes en français et en anglais (selon la langue de Home Assistant)

L'image change toute seule selon ce que tu possèdes :

![Les 6 versions de l'image](images/variantes.png)

(0, 1 ou 2 voitures, avec ou sans chauffe-eau)

## 📦 Installation

### Home Assistant 2026.11 ou plus récent

1. Va dans **Paramètres → Marketplace**.
2. Choisis **Ajouter depuis un lien**.
3. Colle l'adresse du dépôt : `https://github.com/Biwaire/biwaire-maison-visuelle-card`
4. Installe la carte, puis vide le cache (voir en bas).

### Home Assistant 2026.10 ou plus ancien (HACS)

1. Ouvre **HACS**, puis le menu ⋮ → **Dépôts personnalisés**.
2. Ajoute `https://github.com/Biwaire/biwaire-maison-visuelle-card` avec le type **Tableau de bord** (Dashboard).
3. Installe **Biwaire Maison Visuelle Card**.

### Installation manuelle

1. Copie `biwaire-maison-visuelle-card.js` dans le dossier `/config/www/`.
2. Ajoute la ressource : **Paramètres → Tableaux de bord → ⋮ → Ressources** → `/local/biwaire-maison-visuelle-card.js` (type *Module JavaScript*).

## 🚀 Utilisation

Ajoute une carte **Biwaire Maison Visuelle Card** à ton tableau de bord. C'est tout.

La carte **détecte automatiquement** tes capteurs de puissance (solaire, réseau, batteries, chauffe-eau, voiture…). **Laisse la détection automatique faire, puis corrige les capteurs faux** dans l'éditeur visuel (les champs te proposent tes entités pendant que tu tapes) ou en YAML. La voiture 2 est reconnue automatiquement quand le nom de ses capteurs contient « 2 », « second » ou « deuxième » (ex. `sensor.xxx_voiture_2_puissance`) ; sinon, choisis ses capteurs dans l'éditeur.

Dans l'éditeur, le bloc **Capteurs détectés automatiquement** te montre ce qui a été trouvé, avec un bouton pour copier la détection dans ta configuration.

### Exemple en YAML

```yaml
type: custom:biwaire-maison-visuelle-card
solar_power: sensor.xxx_puissance_solaire
house_power: sensor.xxx_consommation_maison
grid_power: sensor.xxx_puissance_reseau
battery_power:
  - sensor.xxx_puissance_batterie
battery_soc:
  - sensor.xxx_niveau_batterie
water_heater_power: sensor.xxx_puissance_chauffe_eau
water_heater_temp:
  - sensor.xxx_temperature_chauffe_eau
car_power: sensor.xxx_puissance_recharge_voiture
car_soc: sensor.xxx_niveau_voiture
car2_power: sensor.xxx_puissance_recharge_voiture_2
car2_soc: sensor.xxx_niveau_voiture_2
```

Tous les champs sont facultatifs : ce qui n'est pas configuré est détecté automatiquement, et ce qui n'existe pas est simplement caché.

## ⚙️ Options

| Option | Par défaut | Description |
|---|---|---|
| `title` | — | Titre affiché en haut à gauche |
| `solar_power` | auto | Puissance solaire (W ou kW) |
| `house_power` | auto / calculée | Consommation de la maison. Sans capteur : solaire + réseau − charge des batteries |
| `grid_power` | auto | Puissance réseau, **positif = soutirage**, négatif = injection |
| `battery_power` | auto | Puissance des batteries, **positif = charge** (plusieurs capteurs possibles, ils sont additionnés) |
| `battery_soc` | auto | Niveau des batteries en % (plusieurs capteurs possibles, moyenne) |
| `water_heater_power` | auto | Puissance du chauffe-eau |
| `water_heater_temp` | auto | Température(s) du chauffe-eau : un ou plusieurs capteurs (ex. haut et bas du ballon), ou une entité `water_heater` |
| `car_power` | auto | Voiture 1 (la bleue) : puissance de recharge |
| `car_soc` | auto | Voiture 1 : niveau de batterie en % |
| `car2_power` | auto | Voiture 2 (la grise) : puissance de recharge |
| `car2_soc` | auto | Voiture 2 : niveau de batterie en % |
| `car_mode` | `auto` | Voiture 1 : `auto` (cachée si pas de voiture), `show` ou `hide` |
| `car2_mode` | `auto` | Voiture 2 : `auto` (cachée si pas de voiture), `show` ou `hide` |
| `water_heater_mode` | `auto` | `auto` (caché si pas de chauffe-eau), `show` ou `hide` |
| `show_flows` | `true` | Flux animés entre les éléments |
| `show_labels` | `true` | Petits libellés sous les valeurs |
| `show_car_soc` | `true` | Affiche le niveau de la voiture en % |
| `show_water_temp` | `true` | Affiche les températures du chauffe-eau |
| `show_power_badges` | `true` | Petites pastilles des watts envoyés à la voiture et au chauffe-eau |
| `fullscreen_button` | `true` | Bouton plein écran en haut à droite de la carte |
| `auto_detect` | `true` | Détection automatique des capteurs non renseignés |

### Options avancées

| Option | Description |
|---|---|
| `grid_import_power` / `grid_export_power` | Si ton réseau a **deux capteurs** (un pour le soutirage, un pour l'injection) |
| `battery_charge_power` / `battery_discharge_power` | Si tes batteries ont **deux capteurs** (un pour la charge, un pour la décharge) |
| `auto_sign` (`true`) | Corrige automatiquement le sens du réseau et des batteries en comparant avec la consommation de la maison (il faut un capteur de consommation) |
| `invert_grid` | Force le sens du réseau (`true` = inversé, `false` = normal) et désactive la correction automatique pour le réseau |
| `invert_battery` | Force le sens des batteries (`true` = inversé, `false` = normal) et désactive la correction automatique pour les batteries |

## 🎨 Couleurs des flux

| Couleur | Flux |
|---|---|
| 🟡 Jaune | Production solaire |
| 🔵 Bleu | Soutirage du réseau |
| 🟢 Vert | Injection sur le réseau / charge des batteries |
| 🟠 Orange | Décharge des batteries |
| 🔴 Rouge | Chauffe-eau |
| 🔷 Cyan | Recharge de la voiture 1 |
| 🟣 Violet | Recharge de la voiture 2 |

## 👥 Rejoindre le groupe

Des questions, des idées, envie de partager ton tableau de bord ? Rejoins le groupe Facebook **Cartes Home Assistant et entraide Biwaire & Tazzdel** :
👉 https://www.facebook.com/share/g/1CZotd3ZxV/

## 🛟 Assistance

L'assistance est assurée **uniquement pour la version officielle non modifiée** de la carte, disponible sur ce dépôt. Si tu as modifié le code, je ne pourrai pas t'aider. Pour un souci avec la version officielle, ouvre une *issue* sur GitHub ou demande dans le groupe Facebook, en précisant ta version de Home Assistant et ta version de la carte.

## 📄 Licence

[Creative Commons BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.fr) : tu peux partager et adapter la carte en citant l'auteur, sans usage commercial et en partageant dans les mêmes conditions.

---

🔄 Après l'installation ou une mise à jour, vide le cache du navigateur (Ctrl + F5) ou de l'application Home Assistant.
