# Planches multi-angles pour Seedance : personnages, tenues, objets

Recherche de décembre 2026 : comment les meilleurs utilisateurs font leurs character sheets
et leurs props references sous plusieurs angles pour Seedance 2.5 et 2.0. Sources : les
guides officiels de BytePlus (ModelArk) pour Seedance 2.0 et 2.5, deux guides de fal, une
vingtaine de blogs et de tests, et des posts de X lus seulement par leurs extraits de
recherche (x.com refuse la lecture des pages sans connexion). Reddit n'a pas pu être lu.
Les liens sont en bas.

Repères de fiabilité : **[officiel]** doc de ByteDance ou BytePlus ; **[fal]** doc d'un
partenaire ; **[plusieurs]** dit par plusieurs sources ; **[un seul]** l'avis ou le test
d'une seule personne.

## 1. Ce qui a changé entre 2.0 et 2.5

- **Seedance 2.0 : pas de planche multi-vues.** Le guide de BytePlus déconseille les
  planches « trois vues » ou multi-vues : le modèle peut lire les angles comme des
  personnes différentes, d'où des jumeaux et une identité qui dérive. Il conseille des
  photos séparées, une personne par image, quatre ou cinq références en tout. Son propre
  exemple d'objet sous plusieurs angles : trois images séparées du même appareil photo.
  [officiel]
- **Seedance 2.5 : les planches multi-vues sont acceptées** comme référence d'un sujet. De
  1 à 5 sujets, une vue ou plusieurs vues par image marchent ; au-delà de 5 sujets, une
  image par vue. De 1 à 8 sujets, c'est le plus stable. fal donne le modèle : quatre
  images d'une même lampe (face, gauche, droite, dos), une par image. [officiel] [fal]
- **Limites (BytePlus, déc. 2026)** : 9 images de référence en 2.0, 30 en 2.5 (10 en
  2.5-flash) ; 30 Mo par image, de 300 à 6 000 px de côté, rapport de 0,4 à 2,5 ; 64 Mo par
  requête. Les références omni ne se combinent pas avec une image de début (comme sur
  Magnific). Les références qui montrent un vrai visage humain sont refusées. [officiel]
- **Résolution des références** : le guide 2.5 conseille de ne pas dépasser la résolution
  de sortie (sinon des textures « en empreinte digitale », pire en 720p) ; des guides
  d'utilisateurs demandent au moins 2K. À tester. [officiel] contre [plusieurs]

**À retenir** : donner chaque angle en **image séparée** (ça marche en 2.0 comme en 2.5) ;
garder une **planche combinée** seulement pour la 2.5, quand on manque de places.

## 2. Combien de vues, et comment les ranger

- **Personnages** : les usages vont de deux à douze vues. Le plus courant : face, trois
  quarts, dos, plus un gros plan. Au-delà de huit panneaux, les détails deviennent trop
  petits ; en dessous de trois vues, le modèle invente le reste. [plusieurs]
- **La même pose neutre dans tous les panneaux.** Le modèle lit l'ordre de la grille comme
  un ordre de plans, et une pose qui change d'un panneau à l'autre comme un mouvement.
  [un seul, cohérent avec les autres]
- **Objets et produits** : une image par vue (face, dos, côté, trois quarts, gros plan de
  l'étiquette) ; ou une planche 3 × 2 d'au moins 2048 px pour gagner des places ; une vue
  « à la main » pour l'échelle. [officiel] [un seul]
- **La vue maîtresse d'un objet est la plus plate** (la vue de face ou de dessus, sans
  raccourci) : un trois quarts déforme tout ce qui en est tiré. Décrire aussi les faces
  cachées. [un seul]
- **Nourriture et plateaux** : aucune règle officielle ni aucun test trouvé. Ce que font
  les gens : une photo du plat fini, et un prompt qui garde exactement la disposition et
  les couleurs. Déduction (non sourcée) : une vue de dessus pour la disposition, plus une
  vue basse de trois quarts pour les hauteurs, en images séparées, déclarées comme un seul
  et même plateau.

## 3. Fond, lumière, ombres

- **Fond neutre uni.** Gris moyen ou blanc : les avis se partagent. Le gris est souvent
  préféré (le blanc « lave » les tissus clairs et fait plastique) ; le blanc marche aussi.
  [plusieurs]
- **Lumière plate, égale, sans ombre portée, la même dans chaque panneau.** Une lumière qui
  change d'un panneau à l'autre se lit comme deux scènes. [plusieurs]
- **Le fond et la lumière de la planche passent dans la vidéo** si le prompt ne les exclut
  pas : un fond est lu comme un lieu. Le look (lumière, couleur) se donne par les plates
  de décor, pas par la planche. [plusieurs]

**À retenir** : le fond blanc du réalisateur tient. Sur un objet blanc (une porcelaine),
le blanc pur efface le bord : un gris très clair est une piste si le modèle perd le bord.

## 4. Les étiquettes et le texte

- **Aucun texte sur l'image** : ni nom de vue, ni flèche, ni mesure. Les étiquettes
  reviennent en lettres déformées dans la vidéo, et le rôle de chaque image se dit dans le
  prompt. [officiel] [plusieurs]

## 5. Ce qui rate, et ce qui le corrige

- **Les jumeaux et les doublons** (l'objet ou la personne en double) : causés par les
  planches multi-vues ou des sujets mal définis ; on ne peut pas les supprimer tout à
  fait. [officiel] [plusieurs] Ce qui aide :
  - nommer chaque sujet et le lier à une seule image ;
  - une règle générale : « un seul exemplaire de chaque personnage et de chaque objet » ;
  - écrire que les N images montrent **un seul et même objet** vu sous N angles, et qu'un
    seul apparaît dans la vidéo ;
  - quatre personnes au plus, et un prompt plus court. [officiel] [fal]
- **La mise en page qui fuit** (panneaux, bordures, fond de studio dans la vidéo) : écrire
  au modèle de ne reproduire ni la grille, ni les étiquettes, ni le fond. [plusieurs]
- **Les petits visages** des panneaux en pied sont recopiés flous : les retirer, ou garder
  un seul grand visage. [plusieurs]
- **L'échelle** : même hauteur de tête ou même remplissage du produit dans chaque
  panneau ; une image à part pour l'échelle, ou une vue « à la main ». [un seul]
- **Une planche sans tête** verrouille la caméra sur les angles qu'elle montre (surtout
  face et dos). [un seul]
- **Ce que montre une référence l'emporte** sur une interdiction du prompt (« pas de X ») :
  retirer X de l'image plutôt que de l'interdire. [un seul]

## 6. Cacher les visages (tenues sans visage)

- Les panneaux en pied **sans tête ou coupés sous le visage** sont la pratique courante ;
  un visage, quand il en faut un, est donné à part. [plusieurs]
- Variantes : le cou fini comme un mannequin, un disque blanc sur le visage, une tête grise
  sans traits, la tête tournée, ou la tenue seule sur un mannequin invisible (« ghost
  mannequin », « flat lay »). [plusieurs] [un seul]
- **La règle du réalisateur** : couper au bout du nez (« the top edge of the frame passes
  through the tip of the nose ») ; elle marche avec GPT Image 2.6 sur des planches de
  quatre panneaux (face, trois quarts, dos, mains), et ne déclenche pas le filtre des
  visages de Seedance.

## 7. Le prompt Seedance qui cite les planches (paraphrases)

- Une phrase par image : « @image N définit [tel aspect] de [tel sujet] ». Jamais plusieurs
  images dans une même phrase. [fal]
- Pour les angles : « @image 1 à 4 montrent la face, la gauche, la droite et le dos d'un
  seul et même objet ; un seul apparaît dans la vidéo ». [fal]
- Le rôle et l'interdit de chaque image : le visage, ou la tenue, ou l'objet seulement ;
  « ne pas copier sa pose, son fond, sa lumière ». [plusieurs]
- L'ordre : les sujets dans l'ordre de leur première apparition, le plus important
  d'abord. [officiel]

## 8. Comment les gens font leurs planches

- Les modèles d'image : GPT Image 2 et 2.5 dominent les modèles partagés sur X ; Nano
  Banana Pro et 2 aussi ; fal pousse Seedream 5.0. [plusieurs] (Pour ce skill : GPT Image
  2.5 ou 2.6, Nano Banana 3.)
- Le plus souvent, un prompt pour toute la planche, à partir d'un portrait validé ; un test
  conseille de dessiner sur une planche puis de la découper en références séparées.
  [un seul]
- Une vidéo de 360° en référence : utile pour certains, coût perdu pour d'autres.
  [un seul ×2]

## 9. Ce qu'on retient pour un kit

1. **Un sujet par image.** Une planche par personne, jamais deux personnes sur la même.
2. **Les angles d'un objet en images séparées**, plus une planche combinée sans texte pour
   la 2.5 seulement.
3. **Fond blanc, lumière plate, la même partout, aucun texte.**
4. **Même pose neutre** sur tous les panneaux d'une tenue ; le bord du cadre au bout du
   nez.
5. **Dans le prompt** : « un seul et même plateau vu sous trois angles, un seul dans la
   vidéo » ; ne copier ni le fond blanc ni la mise en page.
6. **Un objet vu en perspective se contrôle à la règle** : l'ellipse d'un plateau et celle
   de l'objet posé dessus doivent donner le même angle de caméra (rapport hauteur/largeur
   de l'ellipse = sinus de l'angle, corrigé de la forme). Un écart de 8 à 30° entre les
   deux suffit à faire « pas réaliste ». Les modèles d'image dessinent aussi les cylindres
   trop plats et placent la caméra plus haut que demandé (30° demandés, 57° obtenus) :
   mesurer chaque vue, redessiner l'objet seul, puis le corriger par une déformation
   locale mesurée.

## Sources (les plus utiles d'abord)

- Guide Seedance 2.0 de BytePlus : https://docs.byteplus.com/en/docs/modelark/seedance-2-0-prompt-guide
- Guide Seedance 2.5 de BytePlus : https://docs.byteplus.com/docs/en/modelark/seedance-2-5-prompt-guide.md
- Limites de l'API vidéo de BytePlus : https://docs.byteplus.com/en/docs/modelark/create-video-generation-task-api
- Guide fal, Seedance 2.5 : https://fal.ai/learn/devs/how-to-use-seedance-2-5 et https://fal.ai/learn/devs/seedance-2-5-prompting-guide
- Annonce de Seedance 2.5 (31 juil. 2026) : https://seed.bytedance.com/en/blog/one-take-creation-flexible-referencing-introducing-seedance-2-5
- Planches et storyboards, test sur 2.0 : https://www.getstarrd.app/blog/seedance-character-sheet-vs-storyboard-grid
- Planches de produits pour Seedance : https://www.sal-anvarov.com/blog/seedance-reference-sheets-higgsfield
- Scènes cinéma et planches : https://www.claudecodeclub.ai/free-resources/seedance-cinematic-scenes
- Planche contre jeu de références (test) : https://aicinema.substack.com/p/character-sheet-vs-reference-set
- Personnages constants, Seedance 2.5 par Magnific (test) : https://curiousrefuge.com/blog/how-to-create-consistent-ai-characters-tutorial
- Référence vers vidéo, Seedance 2.0 : https://kenerateai.com/blogs/seedance-2-0-reference-to-video-guide
- Posts de X (extraits seulement) : https://x.com/higgsfield_ai/status/2086868408319254972 ; https://x.com/AI__TSUBAKI/status/2071600101500518510 ; https://x.com/opener_ai/status/2079022497459327151 ; https://x.com/minuitIA/status/2080029449169584395 ; https://x.com/HeyAbhishek/status/2098420637631127995

## Pas vérifié

- Le texte entier et les résultats des posts de X ; Reddit.
- Si la 2.5 a vraiment réglé les jumeaux (seulement des affirmations promotionnelles).
- Une règle propre à la nourriture vue sous plusieurs angles.
- Le poids supposé de la première image (« 40 à 50 % de plus », un seul post).
