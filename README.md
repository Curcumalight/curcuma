<p align="center"><img src="icon.png" width="96" alt="Curcuma"></p>

# Curcuma

> **Pour télécharger Curcuma, va sur la page simple : https://curcumalight.github.io/curcuma/**
> *To download Curcuma, use the simple page above.*

**Curcuma transforme ton contrôleur MIDI en surface de commande pour EOS ETC nomad.**
Contrôleurs reconnus : Novation Launch Control XL, Behringer X-TOUCH COMPACT.

Les faders, boutons et encodeurs pilotent la console. En retour, la console leur renvoie ses états : faders motorisés, voyants, anneaux.
Curcuma est livré prémappé : tu branches ton contrôleur et il est prêt à jouer. Pour changer un contrôle, il suffit d'un clic sur le schéma, sans une ligne d'OSC.

- **Pages de faders synchronisées** avec Eos, faders motorisés compris.
- **Gestes de pupitre** : Go et Stop, Bump, Stop et Load par fader, Level Wheel et Rate Wheel.
- **Profils** à enregistrer, à charger et à échanger d'un spectacle à l'autre.

## Télécharger

| Système | Fichier |
|---|---|
| Windows 10 / 11 (64 bits) | [Curcuma-0.6.1-Windows.exe](https://github.com/curcumalight/curcuma/releases/latest/download/Curcuma-0.6.1-Windows.exe), portable, rien à installer |
| Mac Apple (M1, M2…), expérimental | [Curcuma-0.6.1-Mac-Apple.dmg](https://github.com/curcumalight/curcuma/releases/latest/download/Curcuma-0.6.1-Mac-Apple.dmg) |
| Mac Intel, expérimental | [Curcuma-0.6.1-Mac-Intel.dmg](https://github.com/curcumalight/curcuma/releases/latest/download/Curcuma-0.6.1-Mac-Intel.dmg) |

**Préparation du X-TOUCH COMPACT** (à faire une seule fois) :
1. Télécharge [le fichier de réglage](https://github.com/curcumalight/curcuma/releases/latest/download/X-TOUCH-Compact-Reglage-pour-X-TOUCH-Editor.bin) (.bin), branche le X-TOUCH en USB et ferme Curcuma.
2. Dans *X-TOUCH Editor* (logiciel gratuit de Behringer) : *Presets on computer → Load*, et choisis ce fichier.
3. Puis *To hardware → Dump A*.
4. Ferme l'éditeur.

[Conditions d'utilisation](https://curcumalight.github.io/curcuma/conditions.html) ·
[Toutes les versions](https://github.com/curcumalight/curcuma/releases)

**Applications non signées.** Au premier lancement :
**Windows** :
1. Clique sur *Informations complémentaires*.
2. Puis sur *Exécuter quand même*.

**Mac** :
1. Glisse Curcuma dans *Applications*.
2. Ouvre le *Terminal* (⌘ + Espace, tape « Terminal »), colle cette ligne, puis Entrée :

   ```
   xattr -cr /Applications/Curcuma.app
   ```

3. Lance Curcuma. Si macOS bloque encore : *Réglages Système → Confidentialité et sécurité → Ouvrir quand même*.

## Contact

Pour signaler un souci ou proposer une idée : **curcumalight@pm.me**. Tu peux aussi utiliser le bouton « Signaler » dans l'application.

---

### English

Curcuma turns your MIDI controller into a control surface for ETC Eos (nomad). Supported controllers: Novation Launch Control XL and Behringer X-TOUCH COMPACT.
Download it from the table above or from the [releases page](https://github.com/curcumalight/curcuma/releases). The apps are unsigned; see the first-launch notes above.

---

© 2026 Cyrille Morin. Tous droits réservés. Ce dépôt sert uniquement à diffuser l'application, sans son code source.
Curcuma n'est ni affilié à ETC, Behringer (Music Tribe), Novation (Focusrite) ou iCON Pro Audio, ni approuvé par eux. Leurs marques appartiennent à leurs propriétaires respectifs.
