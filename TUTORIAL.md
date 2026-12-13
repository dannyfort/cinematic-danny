# Tutoriel : une DA cinématique, puis un film, avec `cinematic-danny`

Ce tutoriel montre le skill en action sur un exemple simple et générique : la scène
d'ouverture d'un site scroll-world, puis d'un court film, pour un **atelier de menuiserie
artisanale**. Remplacez le décor par le vôtre, la méthode ne change pas.

## Prérequis

- Claude Code, avec le skill installé (`~/.claude/skills/cinematic-danny/SKILL.md`).
- Un navigateur que Claude peut piloter (le navigateur intégré, ou Claude in Chrome) pour
  parcourir [film-grab.com](https://film-grab.com) : le site est gratuit, sans compte.
- Un MCP d'édition d'image par référence (Magnific, Higgsfield, ou équivalent) avec du
  crédit disponible ; pour la partie film, un modèle vidéo (Seedance 2.5).

## Étape 0 — Le brief

Dites simplement à Claude ce que vous voulez, par exemple :

> « Je veux une DA photoréaliste pour la scène d'ouverture de mon site : l'intérieur d'un
> atelier de menuiserie, copeaux de bois en suspension dans la lumière du matin. »

Le skill se déclenche tout seul (DA cinématique, still de film, plate, kit, prompt
Seedance, scroll-world…). Il vous demande vos scènes (pour chacune : le décor, l'action,
la lumière) et, s'il y a une marque, ses trois à cinq repères. Il crée ensuite
l'arborescence `da/<scene>/…`.

**Ce qui compte ici** : soyez précis sur le *décor* et la *lumière*, pas sur le style.
Le style viendra de la référence, pas de votre description.

## Étape 1 — Sourcer les vraies références

La recherche de film-grab trouve des films, pas des décors. Claude commence donc par une
liste de films dont il sait que le décor et la lumière ressemblent au vôtre (des ateliers,
des granges, des intérieurs de bois en lumière rasante du matin), en s'aidant des chefs
opérateurs dont c'est la signature. Il parcourt cinq à huit galeries, puis vous présente
une grille de quatre ou cinq stills, avec pour chacun le film, son chef opérateur et ce
qu'il apporte.

**Votre rôle** : choisir le film et le look qui vous parlent. C'est le moment où le style
du projet se décide : pas dans un prompt, dans un choix d'image.

## Étape 2 — Nettoyer la plate

Pour chaque still choisi, Claude génère une version « vide » : décor identique, lumière
identique, objectif identique, mais sans les personnes ni le mobilier qui ne servent pas
votre scène. C'est cette plate nettoyée qui devient la **DA de référence**.

## 🛑 Gate 1 — Votre validation avant/après

Claude monte une planche comparative (brut en haut, nettoyé en bas) pour chaque scène et
attend. **Rien n'est généré au-delà de cette étape sans votre choix.** (Vous pouvez lever
ce gate vous-même : « pas besoin de me faire valider ». Les planches se font quand même.)

## Étape 3 — Générer les nouveaux axes de caméra

Une fois une plate validée, Claude génère les plans dont vous avez besoin (plongée,
contre-champ, plan large…) en attachant la plate comme référence et en verrouillant
lumière, objectif et étalonnage par une clause écrite mot pour mot. Il donne les
proportions réelles en centimètres (l'établi, le rabot, la main) et écrit le cadre par ses
bords. **Chaque axe est testé sur trois plates différentes** : les sorties d'un modèle
restent imprévisibles, et la comparaison vous protège d'un résultat raté.

## 🛑 Gate 2 — Vous choisissez le plan gagnant

Nouvelle planche, ×3 cette fois. Vous pointez le plan et la plate qui l'accompagne. Ce
choix est consigné dans `da/brief.md`.

## Étape 4 — Le film : un kit sobre, tout le reste en prompt

Pour passer à la vidéo, Claude ne donne pas vos images clés au modèle : elles portent des
erreurs que le modèle recopierait dans tout le plan. Il prépare un **kit** :

- une planche par personnage, sur fond blanc (le menuisier : face, profil, dos, un gros
  plan) ;
- une plate par séquence, dressée mais vide, tirée de vos DA validées ;
- les objets sur fond blanc (le rabot, la pièce de bois finie).

Il vous montre toutes ces entrées **avant la première prise payante**, et attend votre
oui. Puis il écrit **un prompt par scène**, avec ses coupes dedans : le format, le rôle de
chaque référence, le bloc personnage, les plans (« CUT TO »), la direction visuelle, le
son, la continuité. Le geste (le rabot qui glisse, les copeaux qui s'enroulent) est dans
le prompt, jamais dans une image.

Besoin de beaucoup d'axes cohérents, ou du storyboard ? Une **rafale** (burst frame) : une
seule génération de 10 s faite de 20 plans fixes séparés par des coupes sèches, dont
Claude tire une image par plan.

Pour un site scroll-world, les axes validés deviennent aussi les images de départ d'une
chaîne de plans vidéo (chaque plan démarre sur la dernière image réelle du précédent : pas
de fondu, un raccord exact).

## Ce qu'il ne faut jamais faire

- **Ne pas laisser le modèle inventer un style** : si un choix esthétique n'est pas
  couvert par la référence, le skill doit vous poser la question, pas improviser.
- **Ne pas sauter les gates** : même pressé, une génération finale sans DA validée casse la
  cohérence de tout ce qui suit.
- **Ne pas élargir un prompt raté** : si un résultat est mauvais, on re-roll ou on change
  de plate, on ne compense jamais en ajoutant des mots de style.
- **Ne pas donner au modèle vidéo une image qui montre déjà l'action**, ni plus de trois
  références sans rôle écrit.
- **Ne pas montrer les stills de films au client** : ce sont des références internes.

## Résultat attendu

À la fin, vous avez un dossier `da/` complet et traçable (chaque prompt sauvé à côté de sa
sortie), des images qui partagent toutes la même signature optique, parce qu'elles
descendent de la même plate réelle, et un kit prêt à tourner.
