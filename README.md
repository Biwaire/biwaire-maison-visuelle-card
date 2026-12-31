# 🏠 Biwaire Maison Visuelle Card

Une carte **simple et purement visuelle** pour Home Assistant : une maison avec ses panneaux solaires, une ou deux voitures, le chauffe-eau, les batteries et le réseau. **Rien à régler** : la carte affiche les puissances en direct et anime les flux d'énergie entre les éléments. Sous la maison, des **tuiles d'énergie du jour**, et une **deuxième page « Statistiques »** (jour, semaine, mois, année).

![Aperçu de la carte](images/apercu.png)

## ✨ Ce que fait la carte

- 🏠 **Maison** : consommation en direct (calculée automatiquement si tu n'as pas de capteur dédié)
- ☀️ **Solaire** : production en direct, flux animé vers la maison
- ⚡ **Réseau** : soutirage ou injection, avec le bon sens de circulation
- 🔋 **Batteries** : niveau en %, puissance et sens (charge / décharge)
- 🚗 **Une ou deux voitures** : niveau en % et, dans une petite pastille à part, les watts envoyés pour la recharge, **cachées automatiquement si tu n'en as pas**
- 🚿 **Chauffe-eau** : température(s) et, dans une petite pastille à part, les watts envoyés, **caché automatiquement si tu n'en as pas**
- 📊 **Tuiles sous la maison** (en paysage) : Économies, Production, Réseau (depuis / vers), Consommation, Tarif, Batterie (charge / décharge), Autoconsommation, Autonomie et **Coût du jour**
- 📈 **Page « Statistiques »** : onglets **Jour / Semaine / Mois / Année** avec navigation par date, puis **Aperçu / Conso. / Solaire / Batterie / Réseau** (totaux, anneaux, courbes et barres, niveau des batteries sur la journée, économies et CO₂ estimés). Touche une puce pour masquer ou afficher une courbe, touche une barre pour voir sa valeur
- ✨ Flux animés dont la vitesse suit la puissance
- 🖥️ **Plein écran** : un bouton en haut à droite de la carte ; pour en sortir, touche l'écran, la croix ✕, la touche Échap ou le bouton « retour » du téléphone
- 👆 **Glisse un doigt vers la gauche ou la droite** pour passer de la page Maison à la page Statistiques (et inversement), en mode réduit comme en plein écran
- 💤 En plein écran, la croix ✕ et les onglets **Maison / Statistiques** (en bas de l'écran) disparaissent après 10 secondes ; un appui ou un mouvement de souris les fait réapparaître
- 🧭 **Sens corrigé automatiquement** : si ton capteur réseau ou batteries est dans l'autre sens, la carte le repère grâce au bilan de la maison
- 🌗 **Thème jour et nuit** : l'image de la maison passe en version jour quand le soleil est levé, puis en version nuit ensuite ; l'interface reste toujours sombre (option `theme`)
- 🖼️ **12 images** intégrées dans le fichier (6 de jour, 6 de nuit, nouvelles photos de nuit en 2.0.0) : il suffit de copier le `.js`
- 🌍 Textes en français et en anglais (selon la langue de Home Assistant)

L'image change toute seule selon ce que tu possèdes :

![Les 6 versions de l'image](images/variantes.png)

**Nouveau contenu : les tuiles sous la maison et la page Statistiques**

![La page Statistiques](images/rapport.png)

(0, 1 ou 2 voitures, avec ou sans chauffe-eau)

**Nouveau en 2.0.0 : le thème jour**

![Le thème jour](images/jour.png)

![Les 6 versions de jour](images/variantes-jour.png)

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

## 🔀 Ranger les tuiles comme tu veux

Dans l'éditeur visuel, la liste **Tuiles sous la maison** se réordonne en **glissant** chaque ligne ; décoche une tuile pour la masquer. En YAML :

```yaml
tiles_order: [prod, grid, cons, bat, tariff, self, aut, savings]
```

## 💶 Heures creuses / heures pleines

Dans l'éditeur visuel (bloc **Énergie**), renseigne le prix heures pleines, le prix heures creuses et autant de plages d'heures creuses que tu veux. La tuile **Tarif** affiche alors le prix d'achat du moment avec la mention **HC** (vert) ou **HP** (orange), et les **économies** sont calculées avec le bon prix : à l'heure près dans la vue Jour, avec le prix moyen de la journée solaire (8 h – 20 h) pour Semaine, Mois et Année. Sans plages, la carte garde un prix d'achat unique, comme avant.

```yaml
price_buy: 0.2516          # heures pleines
price_buy_offpeak: 0.1696  # heures creuses
offpeak_ranges:
  - "22:00-06:00"
  - "13:00-15:00"
```

## 📊 Tuiles et page Statistiques

Les kWh sont lus dans cet ordre, pour chaque énergie (production, soutirage, injection, charge et décharge des batteries, consommation) :

1. les capteurs que tu as choisis dans l'éditeur (bloc **Énergie**) ;
2. le **tableau de bord Énergie** de Home Assistant, s'il est configuré (les prix d'achat et de revente sont repris aussi) ;
3. les capteurs d'énergie (kWh) trouvés automatiquement ;
4. à défaut, les capteurs de **puissance**, qui sont intégrés sur chaque période.

Les totaux viennent des **statistiques** de Home Assistant : le recorder doit donc être actif.

- **Économies estimées** = énergie solaire consommée sur place × prix d'achat + énergie injectée × prix de revente.
- **Coûts dans Statistiques** (page Aperçu) : une tuile **Coût** qui suit l'onglet choisi (Jour, Semaine, Mois ou Année), calculée de la même façon.
- Si aucun prix n'existe, la carte le déduit de tes capteurs de coût en € (ex. `sensor.cout_conso_annee` ÷ `sensor.conso_annee`). Pour plus de précision, renseigne `price_buy`, `price_buy_offpeak` et `offpeak_ranges`.
- **Coût du jour** = ce que tu as acheté au réseau aujourd'hui, moins ce que tu as revendu, avec le bon prix (heures creuses / pleines comprises). Le prix d'achat est repris du tableau de bord Énergie, détecté tout seul parmi tes capteurs de prix (€/kWh), ou réglé à la main (`price_buy`, groupe « Énergie » de l'éditeur visuel) ; la tuile s'affiche en dernier ; si tu as déjà rangé tes tuiles dans l'éditeur, coche-la dans la liste pour la voir.
- **Autoconsommation** = part de la production solaire consommée sur place. **Autonomie** = part de la consommation couverte sans le réseau.
- **CO₂ évité** = énergie solaire consommée sur place × `co2_factor` (0,06 kg par kWh par défaut, à adapter).
- **Option Tempo (EDF)**, en **bêta** (pas encore testée avec un vrai capteur Tempo, retours bienvenus dans le groupe Facebook), désactivée par défaut : dans l'éditeur visuel, groupe **Option Tempo**, coche *Activer Tempo*, puis renseigne les 6 prix (bleu, blanc, rouge, heures creuses et pleines). Deux petites pastilles rondes (**aujourd'hui** et **demain**) apparaissent en haut à droite de la tuile Tarif.

  ![L'option Tempo](images/tempo.png)
 Les capteurs de couleur sont détectés automatiquement (états bleu / blanc / rouge) ; sinon choisis-les dans l'éditeur. Heures creuses par défaut : 22 h – 6 h. Le coût des jours passés utilise l'historique de couleur de Home Assistant (par défaut 10 jours) ; au-delà, la carte estime avec une année Tempo type (300 jours bleus, 43 blancs, 22 rouges).
- Pas de capteur de prix ? Dans l'éditeur visuel, ouvre le groupe **Prix de l'électricité** : prix d'achat, prix de revente, prix en heures creuses, et deux tranches de prix supplémentaires (tarif à 3 ou 4 prix, type Tempo). Chaque tranche accepte jusqu'à **4 plages horaires** (début et fin, au sélecteur d'heure). Les heures hors tranches utilisent le prix d'achat principal. Rien à écrire en YAML.
- Tu ne veux que le visuel ? Mets `show_stats: false` et `show_report: false`.

## 🧩 Il manque des capteurs ? Crée-les dans `configuration.yaml`

La carte a besoin de **puissances** (W ou kW) pour la maison en direct, et de **énergies** (kWh) pour les tuiles et la page Statistiques. Si ton installation ne les donne pas toutes, tu peux les fabriquer toi-même. Les exemples ci-dessous utilisent des entités `sensor.xxx_…` : remplace-les par les tiennes (Outils de développement → États).

> 💡 Si tu as déjà une clé `template:` ou `sensor:` dans ton fichier, **ajoute** tes capteurs dedans au lieu d'en créer une deuxième (une même clé ne peut apparaître qu'une fois). Les noms de tes capteurs aident la détection automatique : garde les mots `solaire`, `reseau`, `maison`, `batterie`, `chauffe_eau`, `voiture`, `voiture_2`.

### 1. Puissances (capteurs « modèle »)

**Ton compteur donne un seul capteur de réseau signé (positif = soutirage, négatif = injection)** : sépare-le en deux. La carte corrige aussi le sens toute seule, donc tu peux aussi n'en donner qu'un.

```yaml
template:
  - sensor:
      - name: "Réseau soutirage puissance"
        unique_id: bw_reseau_soutirage_puissance
        unit_of_measurement: "W"
        device_class: power
        state_class: measurement
        state: "{{ [ states('sensor.xxx_reseau_puissance') | float(0), 0 ] | max }}"

      - name: "Réseau injection puissance"
        unique_id: bw_reseau_injection_puissance
        unit_of_measurement: "W"
        device_class: power
        state_class: measurement
        state: "{{ [ (states('sensor.xxx_reseau_puissance') | float(0)) * -1, 0 ] | max }}"
```

**Batterie avec un seul capteur signé (positif = charge)** : même principe.

```yaml
      - name: "Batterie charge puissance"
        unique_id: bw_batterie_charge_puissance
        unit_of_measurement: "W"
        device_class: power
        state_class: measurement
        state: "{{ [ states('sensor.xxx_batterie_puissance') | float(0), 0 ] | max }}"

      - name: "Batterie décharge puissance"
        unique_id: bw_batterie_decharge_puissance
        unit_of_measurement: "W"
        device_class: power
        state_class: measurement
        state: "{{ [ (states('sensor.xxx_batterie_puissance') | float(0)) * -1, 0 ] | max }}"
```

**Consommation de la maison** : facultatif, la carte la calcule toute seule (solaire + réseau + batteries). Si tu veux ton propre capteur :

```yaml
      - name: "Maison puissance"
        unique_id: bw_maison_puissance
        unit_of_measurement: "W"
        device_class: power
        state_class: measurement
        state: >
          {{ (states('sensor.xxx_solaire_puissance') | float(0))
           + (states('sensor.xxx_reseau_soutirage_puissance') | float(0))
           - (states('sensor.xxx_reseau_injection_puissance') | float(0))
           + (states('sensor.xxx_batterie_decharge_puissance') | float(0))
           - (states('sensor.xxx_batterie_charge_puissance') | float(0)) }}
```

**Température du chauffe-eau ou niveau de la voiture**, quand l'information n'est qu'un attribut d'une entité :

```yaml
      - name: "Chauffe-eau température"
        unique_id: bw_chauffe_eau_temperature
        unit_of_measurement: "°C"
        device_class: temperature
        state_class: measurement
        state: "{{ state_attr('water_heater.xxx_chauffe_eau', 'current_temperature') | float(none) }}"

      - name: "Voiture niveau batterie"
        unique_id: bw_voiture_niveau
        unit_of_measurement: "%"
        device_class: battery
        state_class: measurement
        state: "{{ state_attr('device_tracker.xxx_voiture', 'battery_level') | float(none) }}"
```

### 2. Énergies en kWh (somme de Riemann)

Si tu n'as que des puissances, Home Assistant peut calculer l'énergie lui-même. **Le plus simple, sans YAML** : Paramètres → Appareils et services → **Entrées** → Créer une entrée → **Intégrale (somme de Riemann)**, avec la puissance en source, préfixe métrique **kilo**, unité de temps **heures**, précision **3**. En YAML :

```yaml
sensor:
  - platform: integration
    source: sensor.xxx_solaire_puissance
    name: "Solaire énergie"
    unique_id: bw_solaire_energie
    unit_prefix: k
    unit_time: h
    round: 3

  - platform: integration
    source: sensor.xxx_reseau_soutirage_puissance
    name: "Réseau soutirage énergie"
    unique_id: bw_reseau_soutirage_energie
    unit_prefix: k
    unit_time: h
    round: 3
```

Crée-en autant que nécessaire : **solaire**, **réseau soutirage**, **réseau injection**, **batterie charge**, **batterie décharge** et **maison**. Pour que la carte les reconnaisse, garde les mots-clés dans le nom (`solaire`, `soutirage` ou `import`, `injection` ou `export`, `charge`, `decharge`, `maison`). Sinon, choisis-les à la main dans le bloc **Énergie** de l'éditeur.

⚠️ Une somme de Riemann **démarre à zéro** le jour de sa création : les statistiques (jour, semaine, mois, année) se remplissent à partir de ce moment, pas avant.

### 3. Appliquer

1. **Outils de développement → YAML → Vérifier la configuration**.
2. Pour les capteurs `template:`, clique sur **Recharger les entités de modèle** ; pour `platform: integration`, **redémarre** Home Assistant.
3. Ouvre l'éditeur de la carte : laisse la détection automatique faire, puis corrige à la main les capteurs qui seraient faux.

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
| `car_name` / `car2_name` | Voiture 1 / Voiture 2 | Nom affiché sur la pastille de chaque voiture (24 caractères maximum) |
| `car2_mode` | `auto` | Voiture 2 : `auto` (cachée si pas de voiture), `show` ou `hide` |
| `water_heater_mode` | `auto` | `auto` (caché si pas de chauffe-eau), `show` ou `hide` |
| `show_flows` | `true` | Flux animés entre les éléments |
| `show_labels` | `true` | Petits libellés sous les valeurs |
| `show_car_soc` | `true` | Affiche le niveau de la voiture en % |
| `show_water_temp` | `true` | Affiche les températures du chauffe-eau |
| `show_power_badges` | `true` | Petites pastilles des watts envoyés à la voiture et au chauffe-eau |
| `fullscreen_button` | `true` | Bouton plein écran en haut à droite de la carte |
| `show_stats` | `true` | Tuiles d'énergie sous la maison |
| `show_report` | `true` | Page « Statistiques » (onglets Maison / Statistiques) |
| `battery_split` | `false` | Page Statistiques : affiche chaque batterie séparément (charge, décharge, courbes) au lieu d'un cumul ; utile si tu as plusieurs batteries (par exemple deux marques) |
| `tiles_order` | toutes | Ordre des tuiles sous la maison (ordre par défaut ci-contre) : `prod`, `grid`, `cons`, `bat`, `tariff`, `self`, `aut`, `savings`. Une tuile absente de la liste est masquée |
| `price_buy` | — | Prix d'achat du kWh (avec heures creuses : le prix **heures pleines**) |
| `price_buy_offpeak` | — | Prix d'achat du kWh en **heures creuses** |
| `offpeak1_start` / `offpeak1_end` … `offpeak4_start` / `offpeak4_end` | — | Jusqu'à 4 plages de la tranche « heures creuses » (prix `price_buy_offpeak`), au sélecteur d'heure |
| `price_tier2`, `tier2_start` / `tier2_end` (puis `tier2_start2` / `tier2_end2` … jusqu'à 4) | — | Tranche de prix supplémentaire 2 : son prix et ses plages |
| `price_tier3`, `tier3_start` / `tier3_end` (idem) | — | Tranche de prix supplémentaire 3 |
| `offpeak_ranges` | — | Ancienne façon, toujours acceptée : Plages d'heures creuses, autant que tu veux, par exemple `['22:00-06:00', '13:00-15:00']` (une plage peut passer minuit) |
| `theme` | `auto` | `auto` : jour quand le soleil est levé (entité `sun.sun`, sinon selon l'heure), nuit ensuite · `day` : toujours l'image de jour · `night` : toujours l'image de nuit |
| `use_energy_dashboard` | `true` | Utiliser le tableau de bord Énergie de Home Assistant |
| `energy_solar`, `energy_grid_import`, `energy_grid_export`, `energy_battery_charge`, `energy_battery_discharge`, `energy_house` | auto | Capteurs d'énergie en kWh (un ou plusieurs, additionnés) |
| `price_buy` / `price_sell` | auto | Prix d'achat et de revente par kWh (nombre ou entité) |
| `co2_factor` | `0.06` | kg de CO₂ évités par kWh solaire consommé |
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
