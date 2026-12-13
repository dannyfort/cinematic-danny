---
name: cinematic-danny
description: >
  La méthode de Danny (réalisateur, AI Producer) pour des images et des vidéos IA qui ont
  l'air tournées : le look se prélève sur des stills de vrais films trouvés sur
  film-grab.com, nettoyés en plates vides puis déclinés en nouveaux axes verrouillés sur
  leur lumière, leur optique et leur étalonnage ; le modèle vidéo reçoit un kit sobre
  (planches sur fond blanc, plates de décor) et tout le reste passe par le prompt. À lire
  AVANT la première génération dès qu'il s'agit d'une DA photoréaliste ou cinématique, de
  références de films, d'un still à nettoyer, d'un nouvel axe, de plates, d'un kit, de
  character sheets, d'un storyboard, d'une rafale de plans (burst frame), d'un prompt
  vidéo (Seedance, Kling, Veo), d'images (GPT Image, Nano Banana, Magnific, Higgsfield) ou
  d'un scroll-world, et quand le réalisateur dit « refais », « plus réaliste », « plus
  cinéma ». RÈGLE D'OR : le réalisateur décide de tous les choix visuels.
---

# cinematic-danny : des images IA qui ont l'air tournées

Un seul principe, en deux temps : **le modèle ne décide de rien.** Le look vient du vrai
cinéma (partie A : la DA, prélevée sur des stills de films). La direction vient du
réalisateur, par un kit de références sobres et un prompt écrit (partie B : diriger le
modèle vidéo). La cohérence vient des références, jamais de l'imagination du modèle.

**Le réalisateur décide de tout.** Jamais de génération finale sans DA validée, jamais de
choix esthétique silencieux. En cas de doute : une planche comparative et une question.
Il peut lever un gate lui-même (« pas besoin de me faire valider ») : on enchaîne alors,
mais les planches se font quand même et se montrent à la fin.

## Quatre objets, à ne jamais confondre

| Objet | À quoi il sert | Va au modèle vidéo ? | Se montre au client ? |
| :--- | :--- | :--- | :--- |
| Still de film (la référence de look) | Prélever la lumière, l'optique, le grain, l'étalonnage | Non : on lui donne nos plates, tirées de lui | Jamais tel quel |
| Image d'intention (mood, image clé fixe) | Discuter une ambiance en interne | Non, jamais | Avec prudence, et jamais sous le nom de storyboard |
| Kit (planches, plates, objets) | Nourrir le modèle | Oui, c'est fait pour | Non : c'est de l'atelier |
| Storyboard | Donner la direction du film | Sans objet | Oui : des captures tirées des tests d'animation, dans l'ordre du film |

Appeler « storyboard » une série d'images d'intention coûte cher : le client les lit comme
des plans finis et les juge comme tels. Le storyboard réaliste vient **après** les
premiers tests d'animation, pas avant.

---

# Partie A — La DA, prélevée sur de vrais films

## Étape 0 — Le brief et les repères du client

La cause la plus chère d'un refus n'est pas la qualité, c'est la direction. Avant toute
série :

1. Établir avec le réalisateur la liste des scènes. Pour chacune : `id`, décor (ce qu'on
   doit voir), action (ce qui s'y passe), lumière et heure.
2. Relire les règles du brief (slides masquées comprises) et la mémoire du projet.
3. S'il y a une marque : regarder son film. C'est lui qui dit l'identité (échelle des
   plans, hauteur de caméra, lumière), avant toute référence extérieure.
4. Écrire les trois à cinq repères du client. Ils iront en tête de chaque prompt, mot pour
   mot, et chaque sortie leur sera opposée avant d'être montrée.
5. Quand deux directions se contredisent (le directeur artistique et la personne qui porte
   le compte), le dire au réalisateur. Ne jamais trancher par une génération.

Créer l'arborescence :

```
da/
  brief.md                     ← le brief validé, les repères, les picks
  <scene>/
    ref-raw/                   ← stills film-grab bruts
    ref-clean/                 ← plates nettoyées (la « DA »)
    angles/                    ← nouveaux axes générés
    boards/                    ← planches de validation
```

## Étape 1 — Le sourcing sur film-grab.com

[FILMGRAB](https://film-grab.com) est une archive gratuite de stills de films : une
galerie par film, plusieurs dizaines d'images chacune, sans compte. Le mode d'emploi
complet : `references/film-grab.md`. L'essentiel :

- **On part des films, pas des mots du décor.** La recherche du site ne lit pas les
  images : elle trouve des titres, des réalisateurs, des chefs opérateurs. Lister d'abord
  cinq à dix films dont on sait que le décor et la lumière correspondent (lieu, époque,
  saison, heure), puis parcourir leurs galeries. Un chef opérateur est une signature de
  lumière : « Cinematographers A-Z » est souvent la meilleure porte d'entrée.
- **Passer cinq à huit galeries en revue** (environ 500 images) et garder **quatre ou cinq
  stills par scène** : de vrais films, vraiment cinématiques, tournés en conditions
  réelles, dont le décor ressemble ou correspond au décor de la séquence.
- **Pleine résolution** : chaque vignette pointe vers l'image entière ; télécharger
  celle-là, jamais la vignette. Ranger dans `da/<scene>/ref-raw/` sous un nom parlant :
  `<scene>_ref<i>_<film-slug>.jpg`.
- Écarter le noir et blanc pour une scène en couleur, les gros plans quand il faut un
  décor, les images qui portent du texte.
- Ne jamais se connecter ni payer quoi que ce soit sur le site à la place du réalisateur.
- **Le look vient de vrais films ou de vraies photos, jamais d'images IA d'un tiers** (les
  tests IA d'une agence, par exemple) : elles apportent leurs défauts.
- Présenter la grille des candidats au réalisateur : c'est presque toujours lui qui
  tranche entre plusieurs films et plusieurs looks.

## Étape 2 — Le nettoyage des plates (la « DA »)

Objectif : une **plate propre du décor**. Retirer personnages, mobilier, accessoires et
tout ce qu'on n'attend pas dans le résultat final. Itérer jusqu'à ce que ce soit propre.

- Outil : **Nano Banana 3 en 2K** (édition par référence), par le MCP Magnific ou
  Higgsfield selon les crédits. Résoudre le slug exact dans le catalogue à l'exécution
  (`images_models_list` / `models_explore`) : ne jamais deviner un identifiant.
- Prompt type : « Remove all people, furniture and props from this frame. Keep the empty
  set exactly as shot: same lighting, same lens, same grain, same color grading.
  Photorealistic, nothing added. » + le still en référence. L'adapter à ce qu'on garde :
  une table dressée garde sa table et sa nappe, mais perd la vaisselle ; une main et ses
  outils partent.
- Sauver en PNG dans `ref-clean/` : `<scene>_da<i>.png`. Une plate nettoyée = **une DA**.

## 🛑 GATE 1 — Validation des DA (avant/après)

Monter pour **chaque scène** une planche `boards/<scene>_da_avant-apres.png` (ffmpeg
hstack/vstack : en haut le still brut, en bas la plate nettoyée) et la **montrer au
réalisateur**. Attendre ses picks. Ne rien générer avant.

## Étape 3 — Les nouveaux axes de caméra

Depuis chaque DA validée, générer les axes nécessaires (contre-champ, plongée, plan large,
axe d'entrée de la caméra…) :

- **Modèles** : GPT Image 2.5 ou 2.6 Sunburst, Nano Banana 3 (pas Nano Banana 2 ni 2.1) ;
  Seedream 5 Pro reste une alternative à comparer. En pratique, GPT Image 2.6 tient le
  mieux le grand soleil et les cadres qui cachent les visages ; Nano Banana 3 fait des
  gestes plus nets en plan serré, mais montre des visages dans les plans larges et rend
  une lumière plus plate. Sur une direction importante : Nano Banana 3 sur les trois
  plates, plus une GPT Image 2.6, et on compare.
- **Les références, trois au plus, chacune avec son rôle** : image 1 = la plate (lumière,
  optique, grain, étalonnage, et le lieu) ; image 2 = un mood de stylisme (tenues) ;
  image 3 = le produit, tiré de sa vraie photo.
- **La clause, verbatim, dans chaque prompt** : `Consistant lighting from <<refimg>>,
  intégration réaliste. Keep perfect consistant aesthetic and cinematic style from
  <<ref>>, consistant color-grading, lighting, and lens aesthetic from <<ref>>`.
  Remplacer `<<refimg>>` / `<<ref>>` par la désignation de la référence que reconnaît le
  MCP utilisé (`@img1` sur Higgsfield, `the attached reference image` sur Magnific) ; la
  clause reste, avec la même désignation à chaque fois.
- **Décrire le nouvel axe précisément** (position de caméra, focale ressentie, ce qui
  entre dans le cadre). Ne JAMAIS redécrire le style : il vient de la référence.
- **La DA verrouille la lumière, l'optique, le grain et l'étalonnage, pas forcément le
  décor.** Si le plan l'exige, le décor peut s'écarter de la plate (une ville floue en
  arrière-plan, une verrière au lieu d'un salon) : le décrire précisément, la clause
  assure l'intégration dans le look.
- **Les proportions réelles en centimètres**, dans un paragraphe « Real-world proportions,
  strictly » (le plat, le produit, la main), puis une mesure sur la sortie : les écrire ne
  suffit pas.
- **Le cadre s'écrit par ses bords.** Pour cacher un visage : « the top edge of the frame
  passes through the tip of their noses ». « Hide faces » les fait cacher dans les mains ;
  « seen from the chest down » a déjà donné un corps sans tête.
- **Un objet de marque complexe vu en perspective** (un plat garni porté par quelqu'un)
  peut n'être que décrit : le vrai, validé, se réintègre à la fin par retouche locale sur
  l'image choisie (voir « Régénérer et retoucher »).

### Règle des 3 DA (obligatoire)

Les sorties sont imprévisibles : **chaque prompt d'axe est testé sur trois DA
différentes** (trois plates nettoyées distinctes) pour comparer. Sauver les trois sorties
côte à côte dans `boards/<scene>_<axe>_x3.png`.

## 🛑 GATE 2 — Validation des axes

Présenter les planches ×3 au réalisateur. Il choisit l'axe et la DA gagnants par plan.
Consigner les picks dans `da/brief.md`.

---

# Partie B — Diriger le modèle vidéo : un kit sobre, tout le reste en prompt

## L'idée

En IA, on n'anime plus chaque image en vidéo. On donne au modèle des références de
personnages (planches sur fond blanc), des plates de décor, les objets, et **tout le reste
part en prompt**. Un modèle vidéo recopie ce qu'il voit, défauts compris : une image fixe
très composée (une scène entière, des mains, un produit en perspective) contient toujours
des erreurs d'échelle ou de matière, et donnée en entrée elle les fige dans tout le plan.
Une référence sobre ne porte qu'une information (ce visage, cette tenue, ce décor, cet
objet), et le modèle fait le reste mieux que nous : le mouvement, la lumière, le réalisme.

## Le kit : peu d'images, et sobres

- **Personnages** : une planche par personnage, sur fond blanc (face, dos, profil, un ou
  deux gros plans). Un seul visage par planche : deux visages sont lus comme deux
  personnes. Rien qu'on n'ait pas en photo (pas de corps inventé d'après un selfie). Le nom
  est dans le fichier et dans le prompt, jamais écrit sur l'image. Quand la campagne
  interdit les visages : des planches de tenues coupées au bout du nez, ou de dos.
- **Décors** : une plate par séquence, dressée mais vide (personne, aucune main, aucun
  produit, aucun texte), deux axes au plus. Ce sont des images à nous, tirées des DA de la
  partie A ; le still de film, lui, reste une référence interne.
- **Objets** : le produit et les accessoires sur fond blanc, dans chacun de leurs états.
  Un produit de marque vient de sa vraie photo, jamais d'une génération.
- **Les objets de marque se verrouillent avant toute vidéo.** Aucune prise, même un essai,
  tant que le produit, son contenant et ses packs n'ont pas chacun leur planche validée ;
  décrit par le seul texte, un objet sort faux et change d'un plan à l'autre. Une planche
  par objet, toutes ses vues en **une seule génération** (la matière et la couleur
  tiennent), tirée des vraies images de la marque ; le produit d'abord, puis sa planche
  sert de référence aux objets qui le portent. Les lettres se relisent vue par vue, les
  couleurs de marque se mesurent contre la source. Puis découpe en une image par vue.
- **Sous plusieurs angles** : une image par angle, la vue la plus plate en maître ; une
  planche combinée sans aucun texte seulement pour Seedance 2.5 ; même pose et même
  lumière plate partout ; le prompt dit « un seul et même objet, un seul dans la vidéo ».
  Le détail : `references/planches-multi-angles.md`.
- **Trois références au plus par génération**, souvent une ou deux (jusqu'à cinq ou six
  sur Seedance 2.5 quand chacune a sa phrase de rôle). Chacune a un rôle écrit dans le
  prompt, et souvent un interdit (« take only its light and materials; do not copy its
  people »). Une référence ne se joint jamais « pour voir ».
- **Jamais une image qui montre déjà l'action.** Le geste, les mains qui prennent, le
  chuchotement vont dans le prompt : trop d'images de direction font dérailler le modèle.
- **Aucune surface verte.** Un écran ou une affiche du décor montre la vraie image, posée
  au pixel avant la génération.
- **Une référence de mouvement, une seule** : quelques secondes du film de la marque, sans
  texte ni son, pour la façon de filmer ; jamais pour ses personnes. À essayer avec et
  sans.
- **Un « fond blanc » se vérifie** : GPT Image rend parfois un PNG transparent ; l'aplatir
  sur du blanc, sinon le fond devient noir. Réduire les références à la taille de sortie
  (720 × 1280 pour du 720p vertical).

**Toutes les entrées se montrent au réalisateur avant la première prise payante.** Relire
chaque référence entière, au zoom ×2, par quadrillage (cols, bords, coutures, mains,
autour des logos), corriger, envoyer les fichiers et attendre son oui écrit. Le modèle
amplifie le moindre défaut d'entrée : des dizaines de milliers de crédits sont déjà partis
sur des références fausses.

## Le prompt : tout le reste

Lire `references/prompt-video.md` avant d'écrire un prompt vidéo. L'essentiel :

- **Un prompt par scène, pas par plan**, avec ses coupes dedans (« CUT TO ») et une part
  laissée au modèle : la caméra, les axes, la dynamique. Écrire les temps de l'histoire,
  pas chaque mouvement.
- **Les blocs** : format ; repères du client ; références (rôle et interdit) ;
  personnages (un bloc figé, collé mot pour mot d'un prompt à l'autre) ; plans ; direction
  visuelle (le rendu, réécrit dans chaque prompt, sans nom de réalisateur ni de personne
  réelle) ; son ; continuité.
- **Le cadre par ses bords, les proportions en centimètres**, comme en partie A.
- **Un objet exact qu'on ne peut pas donner sous cet angle se décrit élément par
  élément** : sa forme, sa taille, son angle, puis chaque partie avec sa place, et ce
  qu'il ne contient pas.
- **Aucun logo ni texte confié au modèle.** Ils se posent au montage.
- **Un prompt qui marche sert de modèle aux suivants.**
- **Tourner en Draft ou en 720p, finir en 1080p.** Jamais de 2K ni de 4K en vidéo.
  Chiffrer avant de lancer.
- **Montrer un seul cadrage par film** à la personne qui valide, avant tout volume. Des
  variations d'une même scène ne sont pas des options.

## La rafale (burst frame) : les axes et le storyboard en une génération

Une seule génération vidéo faite d'une rafale de plans fixes séparés par des coupes
sèches, dont on tire une image par plan : visages, tenues, objets et lumière restent
cohérents, en pleine résolution vidéo. Sources, structure, pièges et extraction :
`references/burst-frame.md`.

- **La forme qui a marché sur Seedance 2.5** : 10 s, 20 plans fixes de 0,5 s, en quatre
  temps du film ; dans un temps, tout est figé et seule la caméra change ; d'un temps à
  l'autre, l'action avance. 14 à 21 plans obtenus par génération, dans l'ordre du film.
- **Chaque plan nommé** (focale, côté, hauteur, cadre, sujet), « hard cut » entre chaque
  plan, ni fondu ni musique.
- **Le produit et les tenues en image, toujours.** Décrit par le seul texte, un produit
  sort faux presque à chaque fois ; sans référence de tenue, un mot d'époque donne du
  costume.
- **Un Draft pour la mécanique, le 720p pour le storyboard** ; l'image du milieu de chaque
  plan, une planche contact, le contrôle au zoom avant de montrer.

## Régénérer et retoucher : quoi faire selon ce qui change

| Ce qui doit changer | Ce qu'on fait | Pourquoi |
| :--- | :--- | :--- |
| Un élément d'une image validée (un fruit, un logo, un ourlet) | Un patch : recadrer la zone, générer, recaler la couleur, recoller sous masque fondu, prouver « 0 pixel changé hors du masque ». Repartir de l'image la moins générée, jamais de la version précédente | Chaque passage dans un moteur dégrade les textures et fait dériver les visages |
| Un objet porté ou vu en perspective dans une scène avec des gens | Régénérer la scène entière depuis un prompt très précis qui décrit l'objet ; pas de collage, sauf demande | Un objet validé vu de dessus, donné en référence ou recollé, ressort plat |
| Une vraie personne, un visage | Le plan entier d'un seul tenant, la personne en référence de ressemblance | Une tête recollée se voit toujours |
| Un objet à retirer | En local (LaMa, ou le remplissage de Photoshop), recollé dans le masque | Moins cher, et rien d'autre ne bouge |
| Les références d'une prise vidéo | Les nettoyer d'abord, puis la prise | Le modèle recopie le défaut dans tout le film |
| Un rendu « plus cinéma » | Le look seulement (grain, halation, lumière) ; les couleurs choisies par le client ne bougent pas | Le client tient à son dessin de couleurs |

Trois règles de conduite :

- **Un seul changement par essai payant**, et dire lequel. Ne jamais régénérer ce que
  personne n'a regardé.
- **Lire le retour au mot près, sans surcorriger.** « Une table moins grande » n'est pas
  une table vide ; « épurer » n'est pas retirer les convives. « Refais complètement » se
  refait complètement.
- **Contrôler comme un professionnel refuse un travail** : au zoom, élément par élément
  contre la référence ; les mains, les textes, les échelles, les visages du second plan.
  Nommer chaque défaut. « Identique » ne s'écrit qu'après une planche zoomée.

## Extension scroll-world : les plans-séquences

Si le projet est un scroll-world ou une séquence vidéo : les axes validés deviennent les
**start frames** d'une chaîne vidéo (voir le skill `scroll-world`, architecture A : chaque
leg démarre sur la dernière frame réelle extraite du leg précédent, raccord frame-exact).
Modèle : Seedance 2.5. Le style du prompt vidéo appartient au réalisateur ; template
signature « frozen moment » validé :

> A single continuous handheld handycam shot in slow motion, drifting and weaving
> organically through a completely frozen [SCÈNE/ACTION] scene, every person suspended
> mid-movement like a living diorama. The shaky camera circles and floats slowly.
> Single seamless slow-motion take.

(Slots : la scène et l'action figée, idéalement des actions rapides ou épiques
normalement en mouvement : débris en suspension, masse en plein swing, poussière figée
dans la lumière.)

## Montrer

- Au réalisateur : toujours du visuel (une planche légendée, les fichiers dans la
  discussion). Les meilleures générations se montrent telles que le modèle les a sorties,
  avec leur son d'origine. Un montage est « brut » quand il le dit : ni lissage, ni
  accentuation.
- Au client : des captures des vidéos en guise de storyboard, dans l'ordre du film ;
  jamais les stills de films ; jamais le kit.
- Les messages restent au réalisateur : on rédige, il envoie.

## Les modèles (à relire dans le catalogue avant chaque série)

- Images : GPT Image 2.5 ou 2.6 Sunburst, Nano Banana 3 ; pas Nano Banana 2 ni 2.1.
- Vidéo : Seedance 2.5 pour tourner depuis un kit ; Kling 4.0 pour modifier un film
  existant. Sur Magnific, les références et l'image de début ne se combinent pas.
- Pour un client : le compte du client ou de l'agence, jamais un compte personnel.
- Les prix changent : les lire (`simulate_cost`, `balance`), ne jamais les citer de
  mémoire.

## Hygiène

- Vérifier le solde avant chaque série ; annoncer les coûts au réalisateur avant de
  lancer.
- Sauver chaque prompt à côté de sa sortie (`.txt` du même nom) : reproductibilité.
- Jamais d'upscale ni de retouche non demandés ; jamais de « style » inventé.
- Un résultat raté : re-roll ou changer de DA, mais ne jamais élargir le prompt au-delà du
  brief sans demander.

## Tenir le journal

Ce skill sert à retenir. Après chaque retour du réalisateur sur une image ou une vidéo,
ajouter une entrée datée dans `references/journal-des-regenerations.md` : le projet, ses
mots tels quels, ce qui avait été fait, ce qui a raté, ce qui a fini par marcher, le coût.
Séparer ses mots de l'interprétation (« lecture de Claude »). Avant une nouvelle série,
relire les entrées du même projet et du même type de plan.

Ce journal est **privé** : il garde les mots des clients. Il est ignoré par git et ne se
pousse jamais sur le dépôt public. S'il n'existe pas encore, le créer.

Une règle qui revient trois fois dans le journal remonte dans ce fichier.

## Fichiers

- `references/film-grab.md` : film-grab.com, comment trouver les bons films, parcourir
  les galeries, télécharger en pleine résolution, ranger. À lire avant le sourcing.
- `references/prompt-video.md` : la méthode des trois références, le rôle et l'interdit
  de chaque référence, l'anatomie d'un prompt qui a marché, ce qui a corrigé chaque raté,
  les réglages et les coûts. À lire avant tout prompt vidéo.
- `references/burst-frame.md` : la rafale de plans fixes : d'où elle vient, la structure
  d'un prompt, les durées, les pièges, comment tirer les images. À lire avant de tirer des
  axes ou un storyboard d'une génération.
- `references/planches-multi-angles.md` : les planches de personnages, de tenues et
  d'objets sous plusieurs angles pour Seedance 2.0 et 2.5. À lire avant de faire un kit.
- `references/journal-des-regenerations.md` (privé, hors dépôt) : les repères par
  campagne, puis le journal daté.
