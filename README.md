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

**X-TOUCH COMPACT** : charge une fois [X-TOUCH-Compact-Reglage-pour-X-TOUCH-Editor.bin](https://github.com/curcumalight/curcuma/releases/latest/download/X-TOUCH-Compact-Reglage-pour-X-TOUCH-Editor.bin) dans l'appareil avec X-TOUCH Editor, le logiciel gratuit de Behringer (voir le mode d'emploi).

[Mode d'emploi (PDF)](https://github.com/curcumalight/curcuma/releases/latest/download/Curcuma-Guide.pdf) ·
[Conditions d'utilisation](https://curcumalight.github.io/curcuma/conditions.html) ·
[Toutes les versions](https://github.com/curcumalight/curcuma/releases)

**Applications non signées.** Au premier lancement :
- **Windows** affiche « Windows a protégé votre ordinateur ». Clique sur *Informations complémentaires*, puis sur *Exécuter quand même*.
- **Mac** : ouvre le .dmg et glisse Curcuma dans *Applications* (ne la lance pas depuis le .dmg). Ouvre l'app *Terminal* (le plus simple : ⌘ + Espace, tape *Terminal*, Entrée ; ou Applications → Utilitaires), colle cette ligne puis Entrée :

  ```
  xattr -cr /Applications/Curcuma.app
  ```

  Lance ensuite Curcuma. Sur macOS 14 et avant, le clic droit sur l'app puis *Ouvrir* marche aussi. Autre voie : essaie d'ouvrir l'app, puis *Réglages Système → Confidentialité et sécurité*, en bas *Ouvrir quand même* (le bouton n'apparaît qu'après cet essai). Sans cela, macOS récent (Sequoia, Tahoe) propose seulement de mettre l'application à la corbeille.

## Contact

Pour signaler un souci ou proposer une idée : **curcumalight@pm.me**. Tu peux aussi utiliser le bouton « Signaler » dans l'application.

---

### English

Curcuma turns your MIDI controller into a control surface for ETC Eos (nomad). Supported controllers: Novation Launch Control XL and Behringer X-TOUCH COMPACT.
Download it from the table above or from the [releases page](https://github.com/curcumalight/curcuma/releases). The apps are unsigned; see the first-launch notes above.

---

© 2026 Cyrille Morin. Tous droits réservés. Ce dépôt sert uniquement à diffuser l'application, sans son code source.
Curcuma n'est ni affilié à ETC, Behringer (Music Tribe), Novation (Focusrite) ou iCON Pro Audio, ni approuvé par eux. Leurs marques appartiennent à leurs propriétaires respectifs.
