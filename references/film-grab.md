# Sourcer les stills sur film-grab.com

[FILMGRAB](https://film-grab.com) (film-grab.com) est une archive de stills de films :
pas d'abonnement, pas de compte, et des galeries entières par film.

## Ce qu'est le site

- **Gratuit, sans compte.** Aucune connexion n'est nécessaire pour parcourir ni pour
  ouvrir les images en grand. Le site vit des dons de ses lecteurs (Patreon) : ne jamais
  s'y connecter, s'inscrire ni payer à la place du réalisateur.
- **Une galerie par film.** Chaque fiche porte le réalisateur, le chef opérateur
  (« Director of Photography »), le chef décorateur, la costumière, l'année, parfois la
  caméra et le format d'image ; chacun de ces noms mène à la liste de ses autres films.
  Une galerie compte souvent plusieurs dizaines de stills (`<Film>_01` à `<Film>_57`, par
  exemple), sans légende.
- **Les images sont celles du film**, à usage de recherche et d'étude (« fair dealing »).
  Elles servent de référence interne de look : jamais montrées telles quelles au client,
  jamais livrées.

## Trouver les bons films

La recherche du site (« Search Film, Director or D.P ») **ne lit pas les images** : elle
trouve des titres, des réalisateurs et des chefs opérateurs, pas « un atelier sous la
pluie ». On part donc des films :

1. **Lister cinq à dix films** dont on sait que le décor et la lumière correspondent à la
   scène : le lieu (une serre, une cuisine de ferme, un chantier), l'époque, la saison,
   l'heure, la qualité de lumière (contre-jour de fin d'après-midi, soleil dur, lumière
   tachetée sous les arbres). Sa propre culture de cinéma d'abord, puis une recherche web
   (« films with greenhouse scenes », « best cinematography golden hour interior ») pour
   compléter la liste.
2. **Chercher chaque titre** dans le site, ou passer par les portes d'entrée du menu :
   - « Cinematographers A-Z » : un chef opérateur est une signature de lumière ; ses
     autres films ont souvent la même ;
   - « Directors A-Z », « Production Designers A-Z » (le décor), « Costume Designers
     A-Z » ;
   - « Genre », « Year », « Country », « Aspect Ratio » ;
   - « Films A-Z » pour vérifier qu'un titre y est ; « Random Post » pour se laisser
     surprendre.
3. **Parcourir les galeries en entier**, vignettes à l'écran : cinq à huit galeries par
   projet, soit environ 500 images, donnent largement de quoi choisir.

## Choisir les stills

Garder **quatre ou cinq stills par scène**, et les ranger par famille de lumière quand une
scène en demande plusieurs (une plongée, un jardin, un intérieur). Un bon still :

- est un vrai plan tourné, vraiment cinématique, dont le décor ressemble ou correspond au
  décor de la séquence ;
- montre assez de décor pour être nettoyé en plate (pas un gros plan, sauf si le plan
  voulu en est un) ;
- porte la lumière voulue : c'est elle qu'on prélève, plus que les meubles ;
- est en couleur si la scène est en couleur (un film en noir et blanc s'écarte) ;
- n'a ni texte incrusté, ni sous-titres, ni effet trop marqué qui collerait au résultat.

## Télécharger en pleine résolution

- Chaque vignette de la galerie pointe vers l'image entière, de la forme
  `https://film-grab.com/wp-content/uploads/photo-gallery/<Film>_NN.jpg` (le paramètre
  `?bwg=…` qui suit n'est qu'un anti-cache). La vignette, elle, est sous
  `/photo-gallery/thumb/` : ne jamais la prendre.
- Ouvrir la page du film dans le navigateur (le navigateur intégré, ou Claude in Chrome),
  repérer l'URL pleine taille du still choisi, puis la télécharger directement
  (`curl -L -o da/<scene>/ref-raw/<scene>_ref<i>_<film-slug>.jpg "<url>"`), au lieu de
  passer par le dossier Téléchargements.
- Vérifier la taille réelle de chaque fichier (`ffprobe` ou `sips -g pixelWidth -g
  pixelHeight`) : une image trop petite donnera une plate molle ; la noter dans
  `brief.md`.
- Un still à la fois, seulement ceux qu'on garde : pas d'aspiration de galeries entières.

## Ranger

```
da/<scene>/ref-raw/<scene>_ref<i>_<film-slug>.jpg
```

Dans `da/brief.md`, pour chaque still gardé : le film, l'année, le chef opérateur, le
numéro du still dans la galerie et ce qu'il donne (« contre-jour de fin d'après-midi,
rayons dans les feuilles »). C'est ce tableau qu'on montre au réalisateur avec la grille.
