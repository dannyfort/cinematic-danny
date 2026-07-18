---
name: cinematic-da
description: >
  Méthode de réalisation « DA cinématique photoréaliste » du réalisateur : construire la
  direction artistique d'un projet (site scroll-world, film, séquence générée) à partir de
  STILLS DE VRAIS FILMS sourcés sur flim.ai (abonnement du réalisateur, accessible via
  Claude in Chrome), nettoyés (personnages/mobilier retirés), puis déclinés en nouveaux
  axes de caméra verrouillés sur la lumière/l'optique/l'étalonnage de la référence.
  Déclencher quand l'utilisateur veut : une DA photoréaliste cinématique, des références
  flim.ai, nettoyer une image de film, générer un nouvel axe caméra depuis un still,
  des scènes « frozen moment », ou des assets photoréalistes pour un scroll-world.
  RÈGLE D'OR : le réalisateur décide de TOUS les choix visuels — l'agent prépare,
  présente des planches, et attend validation à chaque gate.
---

# cinematic-da — DA photoréaliste depuis de vrais films

Pipeline en 5 étapes avec **2 gates de validation réalisateur obligatoires**. L'agent ne
« crée » pas la DA : il la **prélève sur du vrai cinéma** (image tournée en conditions
réelles), la nettoie, puis la décline. La cohérence vient de la référence, jamais du
modèle.

**Le réalisateur décide de tout.** Jamais de génération finale sans DA validée. Jamais de
choix esthétique silencieux. En cas de doute sur un choix visuel → planche comparative +
question, pas d'initiative.

---

## Étape 0 — Brief

Établir avec le réalisateur la liste des scènes/sections. Pour chacune :
`id`, décor (ce qu'on doit voir), action (ce qui s'y passe), ambiance lumière/heure.
Créer l'arborescence projet :

```
da/
  brief.md                     ← le brief validé
  <scene>/
    ref-raw/                   ← stills flim.ai bruts (PNG téléchargés)
    ref-clean/                 ← plates nettoyées (la « DA »)
    angles/                    ← nouveaux axes générés
    boards/                    ← planches de validation
```

## Étape 1 — Sourcing des références sur flim.ai

- Passer par **Claude in Chrome** (`mcp__claude-in-chrome__*`) : l'abonnement flim.ai du
  réalisateur y est connecté. Vérifier la session (sinon demander au réalisateur de se
  connecter — ne jamais saisir de credentials).
- Chercher en anglais des images de **vrais films, vraiment cinématiques, tournées en
  conditions réelles**, dont le décor ressemble ou correspond exactement au décor de la
  séquence. Mots-clés décor + lumière + type de plan (ex. « construction site interior »,
  « dust light rays », « wide shot »). Utiliser les filtres flim (shot type, couleur…).
- Collecter **4–5 stills par scène**, en pleine résolution (download PNG — les fichiers
  arrivent dans `~/Downloads`, les déplacer vers `da/<scene>/ref-raw/` avec un nom
  parlant : `<scene>_ref<i>_<film-slug>.png`).
- Présenter la grille de candidats au réalisateur si c'est lui qui tranche entre plusieurs
  films/looks (c'est presque toujours le cas).

## Étape 2 — Nettoyage des plates (la « DA »)

Objectif : une **plate propre du décor** — retirer personnages, mobilier, accessoires et
tout élément non attendu dans le résultat final. Itérer jusqu'à propre.

- Outil : **Nano Banana 2 en 2K** (édition image par référence), via **MCP Higgsfield en
  priorité**, MCP Magnific en secours si crédits Higgsfield épuisés. Résoudre le slug
  exact du modèle à l'exécution via le catalogue (`models_explore` / `images_models_list`
  en cherchant « nano banana ») — ne pas deviner les ids.
- Prompt type : « Remove all people, furniture and props from this frame. Keep the empty
  set exactly as shot: same lighting, same lens, same grain, same color grading.
  Photorealistic, nothing added. » + l'image en référence.
- Sauver en PNG dans `ref-clean/` : `<scene>_da<i>.png`. Une plate nettoyée = **une DA**.

## 🛑 GATE 1 — Validation des DA (avant/après)

Monter pour **chaque scène** une planche `boards/<scene>_da_avant-apres.png` (ffmpeg
hstack/vstack : ligne du haut = brut flim, ligne du bas = nettoyé) et la **montrer au
réalisateur**. Attendre ses picks. Ne rien générer avant.

## Étape 3 — Nouveaux axes de caméra

Depuis chaque DA validée, générer les axes nécessaires (contre-champ, plongée, axe
d'entrée de la caméra, etc.) :

- **MCP Higgsfield en priorité** ; MCP Magnific en secours si plus de crédits.
- Modèle : **Nano Banana 2 en 2K (important)** ; alternative valable : **Seedream 5 Pro**.
- **Attacher la DA en référence image** et inclure OBLIGATOIREMENT, verbatim, dans chaque
  prompt : `keep perfect consistant lighting, consistant camera style and lens aesthetic,
  and color-grading from @img1` (où `@img1` désigne la référence attachée — adapter la
  mention au mécanisme de référence de la plateforme si besoin, mais la clause reste).
- Décrire le nouvel axe précisément (position caméra, focale ressentie, ce qui entre dans
  le cadre) ; ne JAMAIS redécrire le style — il vient de la référence.

### Règle des 3 DA (obligatoire)

Les sorties sont imprévisibles : **chaque prompt d'axe est testé sur 3 DA différentes**
(3 plates nettoyées distinctes) pour comparer. Sauver les 3 sorties côte à côte dans une
planche `boards/<scene>_<axe>_x3.png`.

## 🛑 GATE 2 — Validation des axes

Présenter les planches ×3 au réalisateur. Il choisit l'axe/la DA gagnante par plan.
Consigner les picks dans `da/brief.md`.

## Étape 4 — (Extension vidéo) Plans-séquences

Si le projet est un scroll-world ou une séquence vidéo : les axes validés deviennent les
**start frames** d'une chaîne vidéo (voir skill `scroll-world`, architecture A : chaque
leg démarre sur la dernière frame réelle extraite du leg précédent — handoff frame-exact).
Modèle vidéo : Seedance 2 (Higgsfield). Le style du prompt vidéo appartient au
réalisateur ; template signature « frozen moment » validé :

> A single continuous handheld handycam shot in slow motion, drifting and weaving
> organically through a completely frozen [SCÈNE/ACTION] scene, every person suspended
> mid-movement like a living diorama. The shaky camera circles and floats slowly.
> Single seamless slow-motion take.

(Slots : la scène et l'action figée — idéalement des actions rapides/épiques normalement
en mouvement : débris en suspension, masse en plein swing, poussière figée dans la lumière.)

## Hygiène

- Vérifier le solde de crédits avant chaque batch (`balance` / `account_balance`) ;
  annoncer les coûts au réalisateur avant de lancer.
- Sauver chaque prompt à côté de sa sortie (`.txt` du même nom) — reproductibilité.
- Jamais d'upscale/retouche non demandée ; jamais de « style » inventé.
- Si un résultat est raté : re-roll ou changer de DA, mais ne jamais élargir le prompt
  au-delà du brief sans demander.
