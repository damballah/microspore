# Microspore

**Un jeu d'action-stratégie microscopique, jouable dans le navigateur.**

Jouer gratuitement : **[damballah.itch.io/microspore](https://damballah.itch.io/microspore)** et ici **[damballah.github.io/microspore](https://damballah.github.io/microspore)**

<table border="0" style="border: none; border-collapse: collapse; width: 100%;">
  <tr style="border: none;">
    <td align="center" style="border: none; padding: 4px;">
      <img src="images/capture_ecran_accueil.png" alt="Début de partie" width="100%" />
    </td>
    <td align="center" style="border: none; padding: 4px;">
      <img src="images/capture_fiche_microbe.png" alt="Fiche microbe" width="100%" />
    </td>
    <td align="center" style="border: none; padding: 4px;">
      <img src="images/capture_jeu_microbe_1.png" alt="Aperçu du jeu avec un microbe" width="100%" />
    </td>
    <td align="center" style="border: none; padding: 4px;">
      <img src="images/capture_jeu_microbe_2.png" alt="Aperçu du jeu avec un microbe" width="100%" />
    </td>
    <td align="center" style="border: none; padding: 4px;">
      <img src="images/capture_options.png" alt="Menu d'options" width="100%" />
    </td>
  </tr>
</table>

---

## C'est quoi ?

Une goutte d'eau de mare, c'est une jungle. Dans Microspore, tu prends un flacon dans l'armoire réfrigérée d'une biobanque, tu prépares ta lame, tu règles le microscope… et tu te retrouves dans la peau d'un micro-organisme qui doit manger, grandir, se diviser et ne pas finir dans l'estomac d'un autre.

L'idée de départ était simple : **rien d'inventé**. Chaque microbe du jeu existe, et chacune de ses capacités vient de ce qu'on sait vraiment de lui. L'amibe avance avec ses pseudopodes et englobe sa nourriture. La paramécie tire ses trichocystes quand on l'attaque. Le Didinium harponne les paramécies. Bdellovibrio entre dans une bactérie, s'y développe en filament puis la fait éclater. Giardia se colle aux villosités de l'intestin avec son disque ventral et s'enkyste quand le milieu devient hostile. Si un mécanisme n'existe pas dans la nature, il n'est pas dans le jeu.

## Ce qu'il y a dedans

- **10 micro-organismes jouables**, chacun avec sa façon de bouger, de se nourrir et de se défendre :
  *Amoeba proteus*, *Paramecium caudatum*, *Didinium nasutum*, *Stentor roeseli*, *Vampyrella lateritia*, *Bdellovibrio bacteriovorus*, *Myxococcus xanthus*, *Didymium iridis*, *Arthrobotrys oligospora* et *Giardia lamblia*.
- **50 flacons** répartis sur 5 étagères : eaux douces stables ; végétaux, algues et sédiments ; sols humides ; milieux hostiles ; écosystèmes complexes. Chaque flacon a son milieu, sa température, ses proies et ses prédateurs.
- **Des fiches descriptives** pour chaque espèce (locomotion, alimentation, défense, reproduction), avec un petit lien pour aller creuser plus loin.
- Une **animation de laboratoire** entre la biobanque et la lame : porte du frigo, flacon, lamelle, réglage du microscope.
- Éclairage en **fond clair ou fond noir**, comme sur un vrai microscope.
- Musique et bruitages générés en direct, volumes réglables.
- **Français, anglais et espagnol.**
- Clavier, souris, **manette** (testé avec une manette Xbox 360) et **écran tactile** sur mobile (en mode paysage).

## Commandes

| Action | Clavier / souris | Manette |
|---|---|---|
| Se déplacer | ZQSD, WASD ou flèches | stick gauche |
| Action principale | Espace ou clic gauche | A |
| Action secondaire | E ou clic molette | X |
| Défense | F ou C | B |
| Accélérer | Maj ou clic droit | RB / RT |
| Changer de cellule | Tab | Y |
| Fond clair / fond noir | L | Select |
| Pause | Échap ou P | Start |

L'action principale change selon le microbe : phagocyter, harponner, percer, piéger… Les commandes du microbe en cours sont toujours rappelées en bas de l'écran.

## Lancer le jeu en local

Tout tient dans **un seul fichier** : `microspore.html`. Pas de serveur, pas d'installation, pas de connexion requise. Double-clic, et c'est parti.

> Les navigateurs bloquent le son tant qu'on n'a pas cliqué ou appuyé sur une touche : la musique démarre à la première interaction, c'est normal.

## Reconstruire le fichier

Le code est découpé en morceaux dans `src/`, et `build.py` les assemble en un seul HTML (images des mains, logo et image titre compris) :

```bash
python3 build.py
```

```
src/
  00_boot.js      écran de chargement
  00_i18n.js      traductions (généré par tools/gen_i18n.py)
  01_core.js      boucle, entrées clavier / manette / tactile
  02_data.js      espèces, 50 flacons, sauvegarde
  03_cells.js     amibe, paramécie, Didinium, Stentor, Vampyrella
  03b_soil.js     Bdellovibrio, Myxococcus, Didymium, Arthrobotrys, nématodes
  03c_gut.js      Giardia
  04_world.js     milieux, nourriture, bactéries Gram + / Gram −
  05_audio.js     musique et bruitages (Web Audio)
  05_lab.js       animation du laboratoire
  05_title.js     menu principal animé
  06_game.js      déroulement d'une partie
  07_ui.js        interface, biobanque, fiches, options
tools/            génération des traductions, raccords des manches
hands/            illustrations des mains et logo
```

Le rendu passe par [PixiJS v8](https://pixijs.com/) (licence MIT), embarqué dans le fichier.

## Crédits

- **Conception, illustrations des mains et image titre** : Damballah
- **Programmation, micro-organismes, armoire et microscope dessinés par le code** : Claude (Anthropic)
- **Moteur de rendu** : PixiJS v8

Les comportements viennent de la littérature scientifique (protistologie, microbiologie). Si tu repères une erreur de biologie, ouvre une *issue* : c'est le genre de retour qui m'intéresse le plus.
