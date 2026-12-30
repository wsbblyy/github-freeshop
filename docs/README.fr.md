# GitHub FreeShop

Parcourez GitHub comme une boutique d'applications : l'aperçu du projet est visible dès l'ouverture, et s'il existe un installateur, vous pouvez le télécharger directement depuis la carte.

Accéder au site : **[https://github.aiserng.com](https://github.aiserng.com)**

[中文](../README.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · **Français**

---

## Ce que vous pouvez faire ici

### Les cartes affichent l'aperçu et le bouton « Télécharger »
![Les cartes affichent l'aperçu et le bouton « Télécharger »](images/fr/browse-preview-download.png)

Sur la page d'accueil, les cartes montrent de vraies captures et des aperçus de démonstration. Inutile d'ouvrir chaque dépôt pour fouiller le README. Si le projet propose des installateurs de Release, la carte affiche aussi le bouton **Télécharger**.

### Téléchargement direct de l'installateur par plateforme en un clic
![Téléchargement direct de l'installateur par plateforme en un clic](images/fr/quick-download.png)

Un clic sur **Télécharger** ouvre tout de suite une fenêtre de téléchargement rapide. Les installateurs sont classés par Windows / macOS / Linux, avec l'architecture et la taille, et chacun est un lien direct.

### Page de détail avec aperçu visuel et informations regroupées
![Page de détail avec aperçu visuel et informations regroupées](images/fr/detail-preview.png)

La page de détail rassemble l'image d'aperçu, les Stars / Forks, les démos en ligne, ainsi que les liens vers le dépôt GitHub et le site officiel. Vous voyez à quoi ressemble le projet avant d'aller plus loin ou de le télécharger.

---

## Pourquoi GitHub FreeShop

GitHub regorge de bons projets open source, mais les parcourir reste pénible : la recherche oblige à deviner les mots-clés, voir à quoi ressemble un projet demande d'ouvrir son README, et trouver un installateur demande de chercher dans les Releases.

**GitHub FreeShop** indexe de vrais projets open source, les classe et leur ajoute des aperçus. Quand un projet peut être téléchargé, la carte propose directement le téléchargement.

---

## Points forts

### 1. Des aperçus dès l'ouverture
- Les cartes et les pages de détail affichent de vraies captures, des vidéos de démonstration et des liens de démo en ligne.
- **Plus de 53 900** projets ont déjà des aperçus, des vidéos ou des liens de démo en cache.
- Les aperçus viennent du README et du site officiel. Les images de partage et les captures nettes sont privilégiées, tandis que les petites icônes et les vignettes inutiles sont écartées.

### 2. Télécharger l'installateur depuis la carte
- Si un projet a une Release utilisable, sa carte affiche le bouton **Télécharger**. Il n'est pas nécessaire d'ouvrir d'abord la page de détail.
- La fenêtre de téléchargement rapide classe les fichiers par **Windows / macOS / Linux** et propose des liens directs avec l'architecture et la taille.
- Les projets sans installateur n'affichent pas ce bouton.

### 3. Recherche sémantique par IA
- Décrivez ce que vous cherchez en langage naturel. La recherche affiche en direct l'analyse de la demande, l'extraction des mots-clés, l'élargissement aux termes proches et le classement.
- Les noms de dépôt exacts et les correspondances `owner/repo` sont placés en premier.
- Les doublons dus à un renommage ou à un transfert sont fusionnés automatiquement, par exemple `zeit/next.js` → `vercel/next.js` et `shadcn/ui` → `shadcn-ui/ui`. Seul le dépôt actuel reste dans les résultats.

### 4. Listes Awesome, six langues et API gratuite
- **Plus de 13 900** listes Awesome sont transformées en cartes, dans l'ordre du README d'origine.
- L'interface existe en chinois, anglais, japonais, coréen, espagnol et français. Les descriptions sont traduites à la demande, et vous pouvez revenir au texte original.
- **Plus de 1,74 million** de dépôts réels sont indexés (**plus de 169,2 millions de Stars**, **plus de 26,9 millions de Forks**) dans 20 catégories, triables par tendance, étoiles, ancienneté et mise à jour récente.
- Une API gratuite, un Agent Skill et un endpoint MCP permettent aux scripts et aux assistants IA de chercher dans le même catalogue.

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
