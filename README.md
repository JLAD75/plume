# ❦ Plume — Studio Markdown

Un studio de lecture et de mise en forme pour vos documents Markdown, tenant tout entier
dans **une seule page HTML** : sans installation, sans serveur, sans aucune requête réseau.
Ouvrez la page, déposez un fichier `.md`, lisez-le comme un livre.

**➜ Essayer : [jlad75.github.io/plume](https://jlad75.github.io/plume/)** — ou téléchargez
[`index.html`](index.html) et ouvrez-le d'un double-clic, même hors ligne.

## Ce que fait Plume

### Lire

- **Quatre modes de lecture** : défilement continu, **pleine largeur**, page simple, ou
  **double page** façon livre ouvert — orientation portrait ou paysage, au choix.
- **Pleine largeur** : le document occupe tout l'espace libre de l'écran ; les longues
  phrases et les tableaux larges s'y déploient sans défilement superflu.
- **Un vrai livre** : page de garde (titre, auteur, date, statistiques), sommaire avec
  points de conduite et numéros de page cliquables, la couverture seule à l'ouverture,
  et un **tournage de page 3D** — recto et verso fidèles au contenu.
- **Zoom « loupe »** (50 – 200 %) : on s'approche du document sans en changer la
  composition ; une page agrandie se déplace à la molette, comme dans un lecteur PDF.
  En pleine largeur, le texte agrandi se recompose dans la largeur disponible.
- **Recherche** (<kbd>Ctrl</kbd>+<kbd>F</kbd>) : occurrences surlignées dans tous les modes,
  pages comprises, sans tenir compte des majuscules, des accents ni des ligatures.
- Sommaire latéral avec suivi de la position de lecture, thème **sombre** (par défaut)
  ou clair, blocs de code et tableaux trop grands défilables à l'intérieur de la page.

### Organiser

- **Panneau Documents** : les documents ouverts sont listés à gauche, au-dessus du
  sommaire. Chacun garde sa position de lecture d'une session à l'autre (stockage local du
  navigateur). Un point doré signale les modifications non exportées, et un filtre apparaît
  au-delà de huit documents. Dans la barre du haut, le nom du document affiché ramène à la
  liste.
- Ouverture par sélecteur de fichiers ou **glisser-déposer** (plusieurs fichiers à la fois),
  bouton d'**actualisation** pour recharger un fichier modifié en dehors de Plume.
- **Fichiers homonymes** : rouvrir un fichier déjà ouvert le met à jour (Chrome et Edge
  reconnaissent le même fichier sur le disque). Si un autre fichier porte le même nom, Plume
  demande s'il faut le remplacer ou l'ouvrir à côté, sous le nom « rapport.md (2) ». Les
  modifications non exportées ne sont jamais écrasées sans confirmation.
- **Front matter YAML** reconnu — il alimente la page de garde :

  ```yaml
  ---
  titre: Rapport annuel 2026
  auteur: Direction des études
  date: 12 août 2026
  version: 1.4
  description: Synthèse des campagnes de collecte.
  ---
  ```

### Écrire

- Le document est **verrouillé en lecture** par défaut : rien ne s'altère par mégarde.
- Un clic (ou <kbd>Ctrl</kbd>+<kbd>E</kbd>) le déverrouille : on écrit **directement dans
  la page rendue**, comme dans un traitement de texte — styles de titres, gras, italique,
  listes, liens, tableaux depuis la barre d'outils.
- À la sortie, le document est retraduit en **Markdown propre** (front matter compris).

### Diffuser

- **Copier la mise en forme** : à coller tel quel dans Word ou Outlook.
- **Exporter un lecteur autonome** : une page HTML unique embarquant le document *et* le
  lecteur complet, qui s'ouvre dans le mode de lecture choisi — un seul fichier à envoyer.
- Télécharger le **`.md`** source, ou **imprimer en PDF** avec une mise en page
  « encre sur papier » dédiée.

## Markdown pris en charge

Tout GitHub Flavored Markdown : titres ancrés, emphase, code en ligne et blocs colorés
(~40 langages), tableaux avec alignements, listes imbriquées et cases à cocher, citations,
**alertes GitHub** (`> [!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]`, `[!CAUTION]`),
notes de bas de page `[^1]`, images avec légende (depuis le titre), `<kbd>` et HTML en
ligne sanitisé, liens automatiques.

## Raccourcis

| Touche | Action |
| :--- | :--- |
| <kbd>Ctrl</kbd>+<kbd>O</kbd> | Ouvrir des fichiers |
| <kbd>Ctrl</kbd>+<kbd>E</kbd> | Modifier / verrouiller le document |
| <kbd>Ctrl</kbd>+<kbd>S</kbd> | Télécharger le Markdown |
| <kbd>Ctrl</kbd>+<kbd>P</kbd> | Imprimer en PDF |
| <kbd>Ctrl</kbd>+<kbd>F</kbd> | Rechercher dans le document |
| <kbd>Entrée</kbd> / <kbd>Maj</kbd>+<kbd>Entrée</kbd> (ou <kbd>F3</kbd> / <kbd>Maj</kbd>+<kbd>F3</kbd>) | Occurrence suivante / précédente |
| <kbd>←</kbd> <kbd>→</kbd>, molette | Tourner les pages (modes page) |
| <kbd>Début</kbd> / <kbd>Fin</kbd> | Première / dernière page |
| <kbd>Ctrl</kbd>+molette | Zoom |
| <kbd>Échap</kbd> | Verrouiller, fermer la recherche et les panneaux |

## Vie privée

Plume ne fait **aucune requête réseau** : pas de police distante, pas de statistique,
pas d'envoi de contenu. Les documents ouverts et les réglages sont conservés dans le
stockage local du navigateur, sur votre poste, et nulle part ailleurs. Effacez les
données du site pour repartir de zéro.

## Sous le capot

JavaScript vanilla, sans étape de build : le fichier `index.html` est l'application
entière. Cinq bibliothèques y sont embarquées, bannières de licence conservées :

| Bibliothèque | Version | Rôle | Licence |
| :--- | :--- | :--- | :--- |
| [marked](https://github.com/markedjs/marked) | 14.1.3 | analyse Markdown | MIT |
| [DOMPurify](https://github.com/cure53/DOMPurify) | 3.4.13 | sanitisation HTML | Apache-2.0 |
| [highlight.js](https://github.com/highlightjs/highlight.js) | 11.10.0 | coloration du code | BSD-3-Clause |
| [turndown](https://github.com/mixmark-io/turndown) | 7.2.0 | HTML → Markdown (édition) | MIT |
| [turndown-plugin-gfm](https://github.com/mixmark-io/turndown-plugin-gfm) | 1.0.2 | tableaux, tâches, barré | MIT |

Navigateurs : Edge, Chrome et Firefox récents. L'actualisation depuis le disque repose
sur l'API File System Access (navigateurs Chromium) ; ailleurs, le bouton se désactive
proprement.

## Héberger sa propre copie

C'est un fichier statique : n'importe quel hébergement convient. Pour GitHub Pages :
*Settings → Pages → Deploy from a branch → `main` / root*. Un lecteur réseau partagé
ou une pièce jointe font aussi l'affaire — la page fonctionne en `file://`.

---

<p align="center">❦<br><em>Conçu et développé avec <a href="https://claude.com/claude-code">Claude Code</a>.</em></p>
