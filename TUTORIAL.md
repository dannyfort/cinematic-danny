# Tutoriel — construire une DA cinématique avec `cinematic-da`

Ce tutoriel montre le skill en action sur un exemple simple et générique : la scène
d'ouverture d'un site scroll-world pour un **atelier de menuiserie artisanale**. Remplacez
le décor par le vôtre, la méthode ne change pas.

## Prérequis

- Claude Code, avec le skill installé (`~/.claude/skills/cinematic-da/SKILL.md`).
- Un compte [flim.ai](https://flim.ai) actif, et **Claude in Chrome** connecté à votre
  session (le skill ne demande jamais vos identifiants — connectez-vous vous-même dans le
  navigateur avant de lancer le skill).
- Accès à un MCP d'édition d'image par référence (Higgsfield, Magnific, ou équivalent) avec
  du crédit disponible.

## Étape 0 — Le brief

Dites simplement à Claude ce que vous voulez, par exemple :

> « Je veux une DA photoréaliste pour la scène d'ouverture de mon site : l'intérieur d'un
> atelier de menuiserie, copeaux de bois en suspension dans la lumière du matin. »

Le skill se déclenche automatiquement (mots-clés : DA cinématique, film-still, plate
nettoyée, scroll-world…). Il vous demandera de lister vos scènes — pour chacune : le
décor, l'action, l'ambiance lumière. Il crée ensuite l'arborescence `da/<scene>/…`.

**Ce qui compte ici** : soyez précis sur le *décor* et la *lumière*, pas sur le style —
le style viendra de la référence, pas de votre description.

## Étape 1 — Sourcer les vraies références

Claude ouvre flim.ai via Claude in Chrome et cherche des plans de vrais films qui
ressemblent à votre décor (mots-clés anglais : « woodworking workshop », « morning light »,
« wide shot »…). Il vous présente une grille de 4 à 5 candidats.

**Votre rôle** : choisir le film/le look qui vous parle. C'est le seul moment où le style
esthétique du projet se décide — pas dans un prompt, dans un choix d'image.

## Étape 2 — Nettoyer la plate

Pour chaque still choisi, Claude génère une version « vide » : décor identique, lumière
identique, objectif identique, mais sans les personnes ni le mobilier qui ne servent pas
votre scène. C'est cette plate nettoyée qui devient la **DA de référence**.

## 🛑 Gate 1 — Votre validation avant/après

Claude monte une planche comparative (brut à gauche, nettoyé à droite) pour chaque
scène et attend. **Rien n'est généré au-delà de cette étape sans votre choix.**

## Étape 3 — Générer les nouveaux axes de caméra

Une fois une plate validée, Claude génère les plans dont vous avez besoin (plongée,
contre-champ, plan large…) en attachant la plate comme référence et en verrouillant
explicitement lumière/objectif/étalonnage dans le prompt. **Chaque axe est testé sur 3
plates différentes** pour comparer — les sorties d'un modèle génératif restent
imprévisibles, la triangulation est ce qui vous protège d'un résultat raté.

## 🛑 Gate 2 — Vous choisissez le plan gagnant

Nouvelle planche, x3 cette fois. Vous pointez le plan et la plate qui l'accompagne. Ce
choix est consigné dans `da/brief.md` pour rester traçable.

## Étape 4 (optionnelle) — Extension vidéo

Si votre projet est une séquence vidéo ou un site scroll-world, les axes validés
deviennent les images de départ d'une chaîne de plans vidéo (chaque plan démarre sur la
dernière frame réelle du plan précédent — pas de fondu, un raccord pixel-exact).

## Ce qu'il ne faut jamais faire

- **Ne pas laisser le modèle inventer un style** : si un choix esthétique n'est pas
  couvert par la référence, le skill doit vous poser la question — pas improviser.
- **Ne pas sauter les gates** : même sous pression de délai, une génération finale sans DA
  validée casse la cohérence de tout ce qui suit.
- **Ne pas élargir un prompt raté** : si un résultat est mauvais, on re-roll ou on change
  de plate de référence — jamais on ne compense en ajoutant des mots de style au prompt.

## Résultat attendu

À la fin du pipeline, vous avez un dossier `da/` complet, traçable (chaque prompt sauvé à
côté de sa sortie), et un ensemble d'images qui partagent toutes la même signature
optique — parce qu'elles descendent toutes de la même plate réelle, jamais d'un style
"imaginé" par le modèle.
