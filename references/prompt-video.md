# Le prompt vidéo : la méthode des trois références

Une méthode de tournage dans Seedance que le réalisateur suit « au centimètre près »,
puis la recette d'un tournage entier fait sur elle (une soixantaine de prompts, Seedance
2.5 sur Magnific).

## Sept gestes

1. **Une planche de personnages.** Les personnages sont cités par leur nom dans les
   prompts.
2. **Une image de décor par séquence, pas plus.** Tester chaque prompt avec et sans le
   décor : le modèle fait parfois mieux sans.
3. **Une seule référence de mouvement** pour tout le film, quand il en existe une.
4. **Trois références par génération** : le décor, la planche, le mouvement. Trop
   d'informations, et le modèle peine.
5. **Tout le reste est dans le prompt** : la caméra, les focales, les mouvements, le
   rendu. On explique ce qu'on veut en général et on laisse le modèle proposer la caméra.
6. **Un prompt qui marche sert de modèle aux suivants.**
7. **Des générations de 6 à 25 secondes, en plusieurs plans**, en 720p ; on garde les
   meilleures secondes. Les prompts très longs échouent plus souvent.

## Chaque référence a un rôle, et souvent un interdit

| Référence | Son rôle, écrit dans le prompt | L'interdit qui va avec |
| :--- | :--- | :--- |
| La planche | « Use the character reference for exact appearance, proportions… » | « no redesign, no extra limbs, no morphing » |
| Le mouvement | « Use the motion reference for locomotion, physical timing and expressive gestures » | « do not copy its character designs » |
| Le décor | « Use the … reference for lighting, materials and product placement » | aucun : il ne donne que la lumière et les matières |
| Une plaque verrouillée | « Use the supplied end-frame image as a locked background plate. Preserve the logo and tagline exactly » | « No changes to the logo, tagline or background » |

Une référence entre dans une génération quand ce qu'elle porte apparaît dans le plan, et
le prompt dit ce qu'on en prend.

## Ce que le réalisateur y ajoute

- **Un prompt par scène et son multi-cut**, avec une part de créativité laissée au
  modèle. Pas seize générations d'un plan verrouillées par une image de début et de fin.
- **Encore moins d'images.** L'objet seul sur fond blanc, avant et après ; le geste dans
  le prompt.
- **Un bloc personnages figé**, collé mot pour mot dans chaque prompt.
- **Une action et un mouvement de caméra par plan**, deux secondes au moins par plan,
  quatre plans au plus par génération quand le prompt est chargé.
- **Aucun logo ni texte confié au modèle** ; aucune personne réelle ni réalisateur nommé
  (la modération bloque, et le style se décrit).
- **La voix off de la scène peut se donner en référence audio**, pour que le rythme soit
  déjà là.
- **Un plan long** : écrire les temps de l'histoire, laisser les plans au modèle, tourner
  en Draft, contrôler, puis finaliser ce même Draft en 1080p.
- **Deux documents, jamais un seul qui mêle tout** : le kit (personnages, un décor par
  séquence, objets, puis une génération par bloc avec ce qu'on joint et son prompt) et le
  storyboard (les images dans l'ordre du film, la voix off, rien d'autre).
- **Les planches se présentent dans l'ordre du film.**
- **Un journal de tournage** : prompt, références, durée, résolution, crédits, résultat.

## Les réglages (Seedance 2.5 sur Magnific)

`bytedance-seedance-pro-2.5`, mode de plan « manuel » (`promptMode: manual`, le prompt tel
qu'écrit), son sur « effets », sans musique (`noMusic`). 720p pour une scène de 6 à 12 s ;
un plan long : Draft, contrôle, puis le même plan en 1080p. Aucune image de début : avec
des références, elle est refusée. Chaque référence porte un nom court (`modifier_key`) que
le prompt cite : `@usine`, `@pierre`.

## L'anatomie d'un prompt qui a marché

1. **La première phrase dit tout le format** : « Create a 10-second cinematic scene for a
   short film, 16:9, 24fps. One scene in […], two shots with one crisp cut. The lenses and
   the small camera moves are yours. »
2. **Les repères du client**, en bloc, mot pour mot les mêmes dans chaque prompt.
3. **REFERENCE PRIORITY** : une phrase par référence. Ce qu'elle est, ce qu'on en garde
   (« Keep its colours, its shapes »), ce qu'on n'en prend pas (« Do not copy its
   framing », « ignore the white background »), et ce qu'elle montre, décrit en une
   phrase : sans cette description, le modèle invente autre chose.
4. **Un bloc par personnage ou par objet** : son physique, sa tenue, « Exactly one
   Pierre », « He does not talk ». Pour un objet manipulé : sa construction (« a
   double-sided frame, like a playing card »).
5. **THE SCENE** : les plans dans l'ordre, séparés par « CUT TO », chacun avec son cadre,
   son action et sa fin. Un geste s'écrit comme une mécanique : « a single half turn, 180
   degrees, around its vertical axis, the right side coming forward and round to the
   left ». Chaque scène finit par un état visible (« End state: … »).
6. **VISUAL DIRECTION** : le même bloc partout (« Filmed for real, nothing digital […]
   35mm colour film look, fine film grain, gentle highlight halation […] No HDR, no glossy
   CGI, no neon »).
7. **VOICE AND SOUND** : les sons physiques, « No music. No subtitles. »
8. **CONTINUITY** : les comptes (« Two hands only, ten fingers »), l'ordre des états, ce
   qui ne bouge jamais, « No text, logo or number is added. No morphing and no
   dissolve ».

Les transitions sont physiques, jamais des fondus : un objet au premier plan balaie
l'objectif, un raccord sur la matière, un blanc qui remplit l'image. L'interdit s'écrit :
« no portals or morphing backgrounds ».

## Ce qui a corrigé un raté

| Le raté | Ce qui a marché |
| :--- | :--- |
| Un visuel remplacé par un autre | Le décrire en une phrase et écrire « like a photocopy » |
| Un tour complet au lieu d'un demi-tour | Le nombre, l'angle et l'axe du geste |
| Des visuels absents du décor | Les poser au pixel dans l'image du décor, avant la prise |
| Des objets qui pendent au lieu de tomber | Dire ce qu'on prend de la référence, et l'état physique (« loose cubes ») |
| Un texte illisible en gros plan | Interdire le gros plan dessus, ou donner l'image de fin préparée au pixel |
| Un chiffre découpé en molettes | L'imprimer d'un bloc |
| Un visage caché dans les mains, ou une tête coupée dans le vide | Écrire où passe le bord du cadre (« the top edge of the frame passes through the tip of their noses ») |

## Pour une campagne de marque

- La planche de personnages devient une **planche de tenues** sur fond blanc, cadrée au
  bout du nez, tirée de la photo de stylisme que le client a validée.
- La référence de mouvement devient **quelques secondes du film de la marque**, sans texte
  ni son, avec son rôle (« only for the way of filming ») et son interdit (« do not copy
  its people, its recipes, its cuts »). À essayer avec et sans.
- Le produit vient des **pixels du visuel du client**, détourés ou recadrés sur blanc,
  jamais régénérés ; un pack filmé de près se repose au montage, donc ses plans sont en
  caméra fixe.

## Les coûts

À titre d'ordre de grandeur (crédits Magnific, fin 2026) : 6 s en 720p, 2 640 ; en
Draft, 1 200 ; en 1080p, 4 740. Un plan de 16 s : 3 200 en Draft, 12 640 en 1080p. Les
prix changent : les relire avec `simulate_cost` avant chaque série, et les annoncer au
réalisateur.

## Contrôler un rush avant de le montrer

Une planche d'images horodatées, les textes et les visuels regardés de près. Un rush dont
un visuel est remplacé ou un texte illisible se refait avant l'envoi. Seule la lecture en
mouvement par le réalisateur tranche sur les sautes : ne pas écrire « sans saute » sur la
foi d'une mesure.
