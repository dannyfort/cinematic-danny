# La « burst frame » : beaucoup d'axes, une seule génération

Recherche faite en décembre 2026 pour tirer le storyboard et un maximum d'axes de caméra
d'un même passage de Seedance 2.5, puis testée sur un projet de marque (§ 8 à § 10).

## 1. Ce que c'est

Une seule génération vidéo de quelques secondes, faite d'une rafale de plans fixes très
courts séparés par des coupes sèches : chaque plan est un autre axe, une autre focale, un
autre cadre, sur le même décor, les mêmes personnes, les mêmes objets et la même lumière.
On ne garde pas la vidéo : on en tire une image par plan. Comme tout sort du même passage
du modèle, les images sont cohérentes entre elles (visages, tenues, objets, lumière), en
pleine résolution vidéo, à la place des planches 2×2 ou 3×3 qu'on fabrique en image.

Deux usages :
- **la couverture d'un instant figé** : le temps est arrêté, la caméra tourne autour du même
  instant (coverage, nouveaux axes d'un plan qu'on a déjà) ;
- **le storyboard en une génération** : chaque plan fixe est une case du storyboard, et
  l'action avance d'une case à l'autre.

## 2. D'où ça vient (auteurs et liens)

- **Kai Turner (@kaigani)**, X, Seedance 2.0, l'origine : 20 images cohérentes en pleine
  résolution d'un coup, à la place des grilles 2×2 ou 3×3 de Nano Banana
  (https://x.com/kaigani/status/2043046509449736338). Le fil complet demande une
  connexion à X : seul son premier message a été lu.
- **Luke Ritchie**, **Tom Kinnersly**, **Dennis Mohr** (LinkedIn) : un storyboard dans un
  seul prompt de 5 s ; « 20+ consistent angles in a single Seedance 2 video generation » ;
  passer la vidéo en vrai 24 ou 25 images/s réduit le scintillement de Seedance 2.0 ; une
  couverture qui garde la continuité de l'espace.
- **Framer (@Framer_X)**, X, repris sur Threads par @bressane : une image source, un test de
  20 plans ; l'action et le décor fixes, des coupes sèches de moins d'une seconde, seuls
  changent la position de la caméra, l'angle, la focale et le cadre
  (https://x.com/Framer_X/status/2097866953079853263,
  https://www.threads.com/@bressane/post/DdKjmkdD-Xj/).
- **Henry Daubrez (@henrydaubrez)**, X : « 20 shots in one go », un prompt qui commence par
  un style commun (lumière constante, même décor, seule la caméra change), puis les 20
  plans ; dans les réponses, Rich Klein : Seedance 2 ajoutait parfois des transitions et
  faisait moins de plans, corrigé par « hard cut between each shot »
  (https://x.com/henrydaubrez/status/2049898766577365232).
- **« Burst Shooting Director »**, 1777.studio, la méthode la plus détaillée, écrite pour
  Seedance 2.5 (https://1777.studio/prompts/burst-shooting-director). Résumé au § 3.
- **ai-video-production-editor** (Ludwig Kienle, GitHub, PR #28) : un bouton « Burst Frame »
  dans un outil de storyboard ; « 5 s, 20 static setups with hard cuts, audio off, no
  voiceover » ; sans image de début, l'instant figé est composé à partir des références et
  décrit dans un bloc de continuité ; les noms des références vont dans un « REFERENCE
  LOCK » (https://github.com/LudwigKienle/ai-video-production-editor/pull/28).
- **La doc officielle de Seedance 2.5** (BytePlus, « Dreamina-Seedance-2.5 series prompt
  guide ») : rien sur la burst frame, mais les règles qui la font marcher ou rater (§ 5)
  (https://docs.byteplus.com/en/docs/modelark/seedance-2-5-prompt-guide).

## 3. La structure d'un prompt (paraphrasée)

1. **Les références d'abord**, chacune liée par son numéro ou son nom (« le décor est
   @plate »). Une référence donne une identité (un visage, une tenue, un lieu), **jamais un
   axe** : aucun plan ne recopie la hauteur, la focale, le cadre ni la place du sujet de
   l'image donnée. Pas d'image de début : la rafale se compose depuis les références.
2. **Une phrase qui dit tout** : le sujet, l'instant, le lieu, et que le temps est arrêté
   (« time is frozen ») ou que chaque plan est une photographie fixe.
3. **La chronologie par secondes entières**, sans trou (0-1 s, 1-2 s…), deux ou trois plans
   par seconde ; chaque plan nomme sa focale en mm, sa grosseur, son sujet et sa place dans
   le cadre (« 85 mm, gros plan, la main de A, tiers gauche »). Une fin par étape
   (« End state: »).
4. **Les contraintes communes** : mêmes personnes, tenues, décor, lumière ; caméra fixe dans
   chaque plan, c'est la coupe qui fait le mouvement ; coupes sèches seulement, ni fondu, ni
   volet, ni panoramique filé ; aucune paire de plans au même cadre ; cadres décentrés par
   défaut ; pas de musique, pas de sous-titres.

Les six « grammaires » de 1777.studio, une par génération : A, le cadre (des compositions de
la même photo) ; B, la focale (24, 35, 50, 85, 135 mm sur un même axe) ; C, l'orbite (des
positions fixes en tournant autour, sans franchir la ligne des 180°) ; D, l'avant-plan (un
objet ou une épaule qui cache et révèle) ; E, le support (16 mm, 35 mm, numérique…) ; F,
l'angle (débullé, contre-plongée, plongée). Option : un plan de masse vu de dessus, en
schéma noir sur blanc, donné en référence pour fixer les positions (jamais en image de
début).

## 4. Durées et nombre de coupes

| Source | Durée | Plans | Tenue d'un plan |
| :--- | :--- | :--- | :--- |
| Kai Turner, Ludwig Kienle | 5 s | 20 | 0,25 s |
| Framer | non dite | 20 | moins d'1 s |
| 1777.studio (Seedance 2.5) | 5 s | 10 à 15, « pas vingt » | 0,2 à 0,35 s |
| Henry Daubrez | non dite | 20 | non dite |
| Nos tests (Seedance 2.5, § 8) | 10 s | 20 demandés, 14 à 21 obtenus | 0,5 s |

Trop de contenu dans une tranche de temps donne des coupes en trop ou des passages sautés
(1777.studio et la doc officielle le disent tous deux).

## 5. Ce qui fait rater, et la parade

| Raté | Parade |
| :--- | :--- |
| Le modèle met des transitions au lieu de coupes, donc moins de plans | « hard cut between each shot », « no fade, no dissolve, no transition » |
| Trop de plans dans une seconde : plans sautés ou fondus | 2 plans par seconde au plus ; une seule action par étape |
| Le corps bouge entre deux plans d'un instant figé | Écrire l'instant figé comme une photo ; aucun mot d'action dans les plans d'un même temps |
| Le modèle recopie l'axe de l'image donnée | Le dire : « take only the place and its light, never its camera » |
| Des textures en « empreinte digitale » dans l'herbe et le feuillage quand la référence est une image IA en haute définition (doc officielle) | Réduire la référence à la taille de sortie (720 × 1280 pour du 720p 9:16) |
| Une image sur trois répétée (images en double) | En tirant les images, prendre le milieu de chaque plan, jamais une image collée à la coupe |
| De la musique malgré « no BGM » (doc officielle) | Énumérer : no music, no score, no melody, no instrumental ; le redire au début et à la fin ; `noMusic` sur Magnific |
| Des sous-titres | « No subtitles » |
| Des lettres fausses sur un objet | Aucune lettre confiée au modèle ; le pack se repose au montage |

## 6. Tirer les images

1. Repérer les coupes : `ffmpeg -i rafale.mp4 -vf "select='gt(scene,0.3)',showinfo" -f null -`
   donne l'instant de chaque changement de plan (seuil à ajuster : 0,15 à 0,4 ; 0,15 a
   bien marché sur nos rafales).
2. Prendre l'image **du milieu** de chaque plan (pas la première après la coupe, souvent
   floue ou mêlée à la précédente), en PNG à la pleine taille.
3. Écarter les doublons (deux plans trop proches) et les plans de moins de 3 images.
4. Planche contact horodatée, puis contrôle au zoom de chaque image retenue (visage, mains,
   objet de marque, lettres).
5. Sur macOS, deux dossiers qui ne diffèrent que par la casse (« F1-b », « F1-B ») n'en
   font qu'un : nommer les plans sans jouer sur les majuscules.

## 7. Sur Magnific (Seedance 2.5, `bytedance-seedance-pro-2.5`)

- Références (images, vidéos) **ou** image de début : jamais les deux. La rafale se fait en
  références, chacune nommée (`modifier_key`) et citée dans le prompt.
- `promptMode: manual` (le prompt tel qu'écrit), `noMusic: true`, son sur « effets ».
- Durée de 4 à 30 s ; résolutions Draft, 480p, 720p, 1080p, 4K. Ordre de grandeur (fin
  2026) : 10 s en 720p, 4 400 crédits ; en Draft, 2 000. Une vidéo en référence change le
  prix. Relire avec `simulate_cost`.
- Les références se téléversent réduites à la taille de sortie (§ 5).

## 8. Ce que les premiers tests ont donné (Seedance 2.5 sur Magnific)

- **La forme qui a marché** : une rafale « par temps ». 10 s, 20 plans fixes de 0,5 s
  (deux par seconde, chronologie en secondes entières), quatre temps du film ; dans un
  temps, tout est figé et seule la caméra change ; d'un temps à l'autre, l'action avance.
  Résultat : 14 à 21 plans distincts par génération, dans l'ordre, dans un seul monde
  (neuf générations sur dix à 18 plans ou plus). Le storyboard et les axes sortent ensemble.
- **Chaque plan nommé** (focale, côté, hauteur, cadre, sujet) et « Hard cut » entre chaque
  plan : les coupes viennent. Une seule référence (la plate ou l'image choisie), réduite à
  720 × 1280, avec son rôle et « jamais sa caméra ».
- **Le Draft** (480 × 854) suffit pour vérifier la mécanique, pas pour tirer un
  storyboard.
- **Ce qui rate** : le produit décrit par le seul texte sort faux (un autre produit de la même famille, une
  conserve, une cloche de la mauvaise forme) ; il est juste quand l'image donnée le montre.
  Les packs décrits reçoivent de fausses lettres malgré « aucune lettre ». Les visages
  remontent dans le cadre dès que deux têtes se rapprochent. Sans référence de tenue, un
  mot d'époque donne du costume.

## 9. La 2e série : les objets en planche, et ça tient

Mêmes films refaits en 480p avec, en références : la plate réduite à la taille de sortie,
la planche validée de chaque objet (une image à plusieurs vues, 2048 px, fond blanc, sans
texte) et les planches de tenues.

- **Les objets sortent justes**, sans doublon : une planche à plusieurs vues est lue comme
  un seul objet quand le prompt le dit (« one single object », « exactly one in the
  video », « never the grid of the reference »).
- **Quatre à six références passent**, chacune avec une phrase de rôle et son interdit ;
  l'objet héros cité en premier.
- **Les tenues coupées au bout du nez** ne déclenchent pas le filtre des visages.
- **Ce qui rate encore** : les petites lettres en 480p ; un contenant que la référence
  montre mais que la scène n'appelle pas ; les visages au rapprochement de deux têtes ; un
  plan en miroir quand le plan nomme un miroir ; un plan zénithal malgré l'interdit.

## 10. La scène racontée, puis la rafale ; le plan large

La recette : la plate du décor, les planches des produits sur fond blanc, et seulement du
prompt ; le prompt raconte d'abord la scène (les actions, dans l'ordre), puis vient la
rafale (18 plans, une coupe sèche entre chacun, l'action qui continue d'un plan à
l'autre), avec des plans larges qui reviennent. Ce que deux prises en 480p apprennent :

- **Jamais « from the doorway » pour un plan large** : Seedance cadre alors par
  l'embrasure, le battant et le chambranle au premier plan. Écrire « from inside the
  room », « no door, no door frame, no wall edge in the foreground », et sortir la porte de
  l'histoire (la clochette sonne hors champ). Corrigé dès la prise suivante.
- **« The framing of @plate » fait recopier la plate entière**, y compris ce qui est posé
  sur ses meubles : dans le dernier plan large, la table est revenue à l'état de la plate,
  sans les produits. Redire dans ce plan ce qui est sur la table, et décrire le cadre en
  mots plutôt que par renvoi à la référence.
- **Une garniture décrite en texte tient** d'un plan à l'autre quand l'objet de marque au
  centre vient de sa planche ; la liste courte et précise (cinq ou six aliments, les
  couleurs, un interdit) suffit.
- **« Seen from behind » ne garde pas les visages hors champ** dès qu'une caméra est placée
  en face ou par-dessus l'épaule : dire où la caméra ne va jamais (jamais face à elle), ou
  couper aux épaules.
- **« Looking down at the table » sort vu de dessus** ; écrire une hauteur et un angle
  (« at chest height, 30 degrees down ») si la plongée est interdite.
- Les plans d'ouverture et de fin « tenus une seconde » sortent un peu plus longs que les
  autres (0,8 à 0,9 s contre 0,5 à 0,6 s) ; 16 et 17 plans obtenus pour 18 demandés.
