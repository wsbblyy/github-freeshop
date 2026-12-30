# GitHub FreeShop

Parcourez GitHub comme une boutique d'applications — explorez, recherchez et découvrez **plus de 1,74 million** de vrais projets open source.

Accéder au site : **[https://github.aiserng.com](https://github.aiserng.com)**

[中文](../README.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · **Français**

---

## Aperçus de l'interface

### Accueil · Mode clair (Material You)
![GitHub FreeShop Accueil Français Mode Clair](images/fr/home-light.png)

### Accueil · Mode sombre (Material You)
![GitHub FreeShop Accueil Français Mode Sombre](images/fr/home-dark.png)

### Page détail et aperçu intelligent (`mrdoob/three.js`)
![GitHub FreeShop Page Détail Français](images/fr/detail.png)

---

## Pourquoi GitHub FreeShop

GitHub regorge d'excellents projets open source, mais y flâner reste fastidieux : la recherche oblige à deviner les bons mots-clés, parcourir des descriptions en anglais fatigue vite, et ouvrir une liste Awesome vous place devant un mur interminable de liens.

**GitHub FreeShop** indexe en continu de vrais dépôts GitHub, les classe par catégories, extrait leurs aperçus visuels et les présente dans une interface fluide façon boutique d'applications — pensée aussi bien pour les humains que pour les assistants IA.

---

## Fonctionnalités clés

### 1. Catalogue en direct et 20 catégories dédiées
- **Plus de 1 747 000** dépôts GitHub réels indexés (**168,7 M+ Stars**, **26,8 M+ Forks**), maintenus à jour par synchronisation incrémentale multi-sources.
- **20 catégories** : IA & LLMs (128k+), Outils Dev (128k+), Données & Automatisation (79k+), Productivité & Bureau (57k+), Web & Frontend (48k+), Backend & Infra (37k+), Sécurité & Réseau (22k+), Finance (16k+), Listes Awesome (13,9k+), Jeux, Médias et design, Entreprise et gestion, Apprentissage et tutoriels, IoT et matériel, Trading, Social et communication, UI & Composants, OS et système, Science et recherche, et Autres Open Source.
- Tri par **Tendances**, **Plus d'étoiles**, **Âge du projet** ou **Mis à jour récemment**.

### 2. Recherche IA intelligente en streaming
- Posez votre question en langage naturel et suivez en temps réel le raisonnement de l'IA : analyse d'intention, mots-clés principaux, expansion sémantique et classement par pertinence.
- Les correspondances exactes sur le nom du dépôt ou `owner/repo` sont automatiquement mises en tête.

### 3. Extraction intelligente des démos et aperçus
- **Plus de 53 700** projets disposent déjà d'aperçus visuels, de vidéos ou de liens de démo en cache.
- Extrait les images depuis le README et le site officiel du projet : détection de `og:image` / `twitter:image` et des variantes haute définition `srcset`, échantillonnage par motif d'URL pour ignorer les grilles de petites vignettes, et vérification des dimensions via en-têtes HTTP `Range`.

### 4. Interface Material 3 / Material You et micro-interactions
- **5 palettes dynamiques + bascule clair/sombre par onde radiale** : thèmes Violet, Ocean Blue, Emerald, Rose et Monochrome avec transition radiale plein écran depuis le bouton.
- **Onglets de tri magnétiques** : pilule animée par physique à ressort et navigation au clavier.
- **Indicateur dynamique IA (Dynamic Notch)** : capsule flottante affichant l'avancement en direct de la recherche IA en streaming, puis se refermant automatiquement.
- **Lightbox vitrée avec zoom** : survolez une vignette pour afficher les actions rapides ; cliquez pour ouvrir le visualiseur plein écran avec zoom 100 %–400 %, déplacement à la souris, navigation galerie et copie du lien.
- **Pied de page ASCII interactif** : bannière pleine largeur `GITHUB FREESHOP` qui ondule et se décode au survol dans la couleur du thème actif.

### 5. Listes Awesome dépliées, dédoublonnage et rafraîchissement silencieux
- **Listes Awesome en cartes** : **plus de 13 900** dépôts Awesome transformés en cartes claires, dans l'ordre exact du README d'origine.
- **Dédoublonnage automatique des dépôts renommés/transférés** : table d'alias fusionnant proprement les migrations (ex. `zeit/next.js` → `vercel/next.js`, `shadcn/ui` → `shadcn-ui/ui`, `comfyanonymous/ComfyUI` → `Comfy-Org/ComfyUI`).
- **6 langues + traduction à la demande** : interface complète en chinois, anglais, japonais, coréen, espagnol et français, avec traduction automatique des descriptions et retour à l'original en un clic.
- **Rafraîchissement silencieux toutes les 30 s** : mise à jour discrète en arrière-plan sans réorganiser les cartes ni perturber votre lecture.

---

## API publique gratuite, AI Skill et MCP (sans inscription, sans clé API)

Prêt à l'emploi pour vos scripts, automatisations et agents IA :

### API HTTP publique (CORS activé)
```bash
curl -s "https://github.aiserng.com/api/search?q=mcp&sort=stars&page_size=5"
```
Tous les endpoints (recherche, détail, catégories, statistiques) sont décrits dans la **[documentation API](https://github.aiserng.com/api.html)**.

### AI Agent Skill
Pointez tout assistant compatible Skill vers cette adresse (`github-freeshop-search`) :
```text
https://github.aiserng.com/skill.md
```

### MCP (Streamable HTTP, sans clé)
```text
https://github.aiserng.com/mcp
```
3 outils inclus :
- `search_projects` — rechercher des projets par mot-clé, catégorie et tri
- `get_project` — récupérer les détails, métriques et aperçus d'un projet
- `list_categories` — lister toutes les catégories et leur volume

> Remarque : l'API interroge l'index propre de GitHub FreeShop et ne relaie pas l'API GitHub. Utilisation quotidienne libre et gratuite — merci de ne pas la soumettre à des outils de test de charge.

---

## Liens

- **Site** : [https://github.aiserng.com](https://github.aiserng.com)
- **Statistiques en direct** : [https://github.aiserng.com/stats.html](https://github.aiserng.com/stats.html)
- **Documentation API** : [https://github.aiserng.com/api.html](https://github.aiserng.com/api.html)
- **Agent Skill** : [https://github.aiserng.com/skill.md](https://github.aiserng.com/skill.md)
- **Endpoint MCP** : `https://github.aiserng.com/mcp`
