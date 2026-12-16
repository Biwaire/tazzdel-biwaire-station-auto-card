# Tazzdel-Biwaire Station Auto Card

La station de recharge de **tazzdel** en carte Home Assistant : chaque batterie est un **robot dans son alcôve**, avec son écran (niveau, puissance, temps avant plein ou réserve). Autour : le ballon d'eau chaude, la borne et la voiture, le réseau, la caméra du plafond qui commente ce qu'elle voit et l'assistante NOVA. Les flux d'énergie bougent en direct.

La carte **trouve toute seule** ton installation **Zendure** (SolarFlow, Hyper…) ou **Izypower / Isypower** (Titan, Link…), ainsi que ton compteur réseau, ta production solaire, ta voiture, ton ballon, tes thermostats, tes caméras et tes scripts.

| Zendure | Izypower |
|---|---|
| ![Zendure](images/zendure.jpg) | ![Izypower](images/izypower.jpg) |

## Installation

**Marketplace** (Home Assistant 2026.11 et plus) : Paramètres → **Marketplace** → **Ajouter depuis un lien** → `https://github.com/Biwaire/tazzdel-biwaire-station-auto-card` → Installer.

> Home Assistant 2026.10 ou plus ancien : HACS → ⋮ → Dépôts personnalisés, même adresse, type *Tableau de bord*.

**Manuelle** : copie `dist/tazzdel-biwaire-station-auto-card.js` dans `/config/www/`, puis ajoute la ressource `/local/tazzdel-biwaire-station-auto-card.js` (type *Module JavaScript*).

🔄 Après une mise à jour, vide le cache du navigateur (Ctrl + F5) ou de l'application Home Assistant.

## Utilisation

Ajoute la carte **« Tazzdel-Biwaire Station Auto (Zendure, Izypower) »** et laisse tout vide : un assistant s'ouvre et affiche ce qu'il a trouvé. Tu valides et c'est parti.

```yaml
type: custom:tazzdel-biwaire-station-auto-card
```

Tes réglages du menu ☰ sont enregistrés dans Home Assistant : tu les retrouves sur tous tes appareils.

## Ce que fait la station

- **Robots** : un robot par batterie. Il se recharge dans son alcôve, lève les mains quand sa batterie alimente la maison, sort se promener quand rien ne se passe et dort la nuit. Le plus chargé montre du doigt le moins chargé.
- **Écrans** : niveau, puissance, courbe du % et temps avant plein ou avant la réserve.
- **Caméra du plafond** : elle suit ce qui se passe et l'explique dans une bulle (ballon qui chauffe, achat en heures pleines, voiture branchée…).
- **Voiture** : elle arrive et repart (capteur « branchée » ou suivi de position), un robot vient la brancher, et elle s'illumine en vert quand sa charge max est atteinte.
- **Ballon** : touche-le pour le piloter (marche / arrêt, consigne, modes) avec une entité `water_heater`. Avec une 2ᵉ sonde, le haut et le bas du ballon s'affichent.
- **Boutons à droite** : 🌡 chauffage (consigne, modes, préréglages de chaque thermostat), 📷 caméras, ▶ scènes et scripts, 🗂 tout en un.
- **Bilan du jour** : produit, autoconsommation, revendu, acheté, voiture, ballon, gain solaire et coût.

## Chauffage, chauffe-eau, caméras et scripts

Sans réglage, la carte prend tous tes thermostats (`climate`), ton chauffe-eau (`water_heater`), tes caméras (8 max) et tes scripts et scènes (10 max).

```yaml
heating:                         # vide = tous les thermostats
  - climate.salon
  - climate.pac
heating_power: sensor.xxx_chauffage_puissance   # facultatif
water_heater_entity: water_heater.xxx
water_heater_temp_bottom: sensor.xxx_temperature_bas   # 2e sonde, facultatif
cameras:
  - camera.xxx_piscine
scripts:
  - script.xxx_forcage_ballon
  - scene.xxx_nuit
show_heating: true               # false = cache le bouton
show_cameras: true
show_scripts: true
show_water_heater_control: true
dashboards: "Maison=/lovelace/maison, Énergie=/energy"   # bouton 🗂, facultatif
```

## La nuit

L'écran peut se tamiser la nuit (désactivé par défaut), avec un réglage séparé pour les cartes et les chiffres, le décor et l'obscurité de la scène. Quand la carte n'est pas à l'écran, l'animation se met en pause.

```yaml
dim_night: true
card_brightness: 0.8
night_brightness: 0.6
night_level: 0.4
```

## Prix, heures creuses et seuils

Tout se règle dans l'éditeur visuel (sections « Prix, heures creuses et seuils » et « Affichage et animations ») ou dans le menu ☰ de la carte.

```yaml
price_buy: 0.2516            # €/kWh
price_buy_offpeak: 0.1696    # prix heures creuses (0 = même prix)
price_sell: 0.13
offpeak_periods: "22:00-06:00, 13:00-15:00"   # plusieurs plages possibles
offpeak_entity: binary_sensor.xxx_heures_creuses   # facultatif, passe avant les plages
soc_min: 15                  # alerte batterie par défaut
battery_capacity: 1.92       # kWh par batterie, pour le temps avant plein / réserve
ev_target: 80                # charge max de la voiture (vert quand atteinte)
ev_target_entity: number.xxx_charge_limit          # facultatif
```

## Réglages dans l'éditeur (facultatif)

Remplis seulement ce qui est mal trouvé. Ce qui est rempli dans l'éditeur passe avant la détection.

```yaml
type: custom:tazzdel-biwaire-station-auto-card
grid: sensor.xxx_total_active_power        # + = achat
solar: sensor.xxx_output_power
ev: sensor.xxx_charging_power
ev_soc: sensor.xxx_state_of_charge
ev_plugged: binary_sensor.xxx_cable_branche
water_heater: sensor.xxx_puissance
water_heater_temp: sensor.xxx_temperature
brand: izypower                             # ou zendure (vide = automatique)
batteries:
  - name: Titan
    level: sensor.xxx_pile_average
    power: -sensor.xxx_bat_in_out
    soc_min: 20                             # ou number.xxx_min_soc
  - name: Link
    level: sensor.xxx_pile_average
    power: -sensor.xxx_bat_in_out
```

- 4 alcôves : une batterie par alcôve. Une alcôve sans batterie affiche « alcôve libre ».
- Puissance : **+ = décharge**. Un `-` devant le capteur inverse son signe. Deux capteurs se combinent avec `|`, par exemple `sensor.xxx_pack_input_power|-sensor.xxx_output_pack_power` (Zendure).
- `invert_grid: true` / `invert_battery: true` inversent tout le réseau ou toutes les batteries si le sens est faux.

### Capteurs détectés

| Marque | Niveau | Puissance |
|---|---|---|
| Zendure | `…_electric_level` | `…_pack_input_power` (décharge) et `…_output_pack_power` (charge) |
| Izypower | `…_pile_average` | `…_bat_in_out` ou `…_ac_input_and_output` |

## Crédits

Création : **tazzdel** · Intégration en carte : **Biwaire**

## Licence

[CC BY-NC-SA 4.0](LICENSE) : partage et modification autorisés, sans usage commercial, en citant les auteurs et sous la même licence.

## Assistance

L'aide est donnée uniquement pour la version officielle, non modifiée, de ce dépôt.
