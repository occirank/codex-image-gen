# 🎨 Codex Image Gen — skill Claude Code

> Skill créé et partagé par **Jérémy Santos**.
> • LinkedIn : https://www.linkedin.com/in/jeremy-santos-seo/
> • Site : https://www.jeremy-santos.com/
> • Occirank : https://occirank.fr/

Pipeline de génération d'images pour **Claude Code**, entièrement déléguée à **Codex CLI** et à son outil de génération natif `image_gen` (fonctionne sous une session ChatGPT, **sans clé API**). Le skill **construit lui-même** un prompt image détaillé (aucune dépendance ; un générateur de prompt externe reste branchable, voir plus bas), range chaque image dans un dossier dédié par sujet, écrit des sidecars (`prompt.txt`, `metadata.json`), et sait décliner un même visuel vers des dizaines de formats (réseaux sociaux, web, ads, print…).

Il gère aussi la **génération guidée par photo de référence** (`-i`) : partez d'un portrait pour préserver un visage, ou d'un packshot pour garder un produit.

---

## Ce que fait le skill

- **Génération déléguée à Codex** — Claude n'appelle aucun outil d'image de son côté ; tout passe par Codex, avec vérification du fichier produit sur disque.
- **Deux moteurs** : `image_gen` natif (défaut, sans clé) ou l'API OpenAI `gpt-image-2` si vous fournissez une clé (contrôle strict du modèle).
- **Photo de référence** pour l'édition guidée (préserver un visage, un produit, une identité).
- **Catalogue de typologies** : avatars/logos/icônes, LinkedIn, Instagram, Facebook, X, YouTube, TikTok, Pinterest, Twitch, Discord, Google Business, Google/Meta/LinkedIn Ads, email, e-commerce, print — avec zones sûres par plateforme.
- **Mode web** : dérivés WebP/AVIF responsives, budgets de poids, `alt` SEO, snippet `<picture>` / `<Image>` selon le framework détecté.
- **Déclinaisons multi-formats** depuis un master unique, sans régénérer.

---

## Prérequis

- **Claude Code** (CLI, desktop ou IDE).
- **[Codex CLI](https://github.com/openai/codex)** installé et authentifié :
  - soit une **session ChatGPT** (`codex login`) → moteur `image_gen`, sans clé ;
  - soit une **clé API OpenAI** dans l'environnement (`OPENAI_API_KEY`) → moteur `images_api` avec `gpt-image-2`.
- **macOS** (les commandes de post-traitement utilisent `sips`, natif ; `magick`/`cwebp`/`avifenc` optionnels pour les dérivés web).

Aucune autre dépendance : le skill construit lui-même ses prompts image (voir la section « Optionnel — brancher un générateur de prompt »).

---

## Installation

1. Copiez le dossier `codex-image-gen/` dans vos skills Claude Code :

   ```bash
   cp -R codex-image-gen ~/.claude/skills/
   ```

2. Lancez Claude Code et demandez simplement une image (« génère-moi une illustration de… »). Le skill se déclenche automatiquement.

3. **Au tout premier lancement**, Claude affiche le crédit d'auteur puis vous pose quelques questions de personnalisation (voir ci-dessous). La configuration est écrite dans `~/.codex-image/config` et n'est plus redemandée ensuite.

---

## Personnalisation

À l'onboarding, vous choisissez :

| Réglage | Rôle | Défaut |
|---|---|---|
| **Dossier de sortie** | Où sont rangées les images générées | `~/Pictures/Codex Images` |
| **Moteur préféré** | `image_gen` (sans clé) ou `images_api` (clé OpenAI) | `image_gen` |
| **Format par défaut** | Taille quand la demande ne donne aucun signal | `1024x1024` |
| **Identité pour slugs** | Préfixe optionnel pour vos portraits perso | vide |

Ces valeurs vivent dans `~/.codex-image/config`. Pour **refaire l'onboarding**, supprimez ce fichier :

```bash
rm ~/.codex-image/config
```

---

## Utilisation (exemples)

- « Génère-moi un lion mafieux dans la savane avec un cigare. »
- « Il me faut le hero de la page d'accueil du site du cabinet d'avocats. » (mode web, dérivés + snippet)
- « Reprends cette image et sors-moi tous les formats paysage : og, miniature YouTube, post Facebook. » (déclinaison, zéro régénération)
- « Génère une image de moi tenant un léopard en laisse. » (en fournissant le chemin d'une photo de référence → visage préservé)

Chaque génération produit, à côté de l'image : `prompt.txt` (le prompt exact) et `metadata.json` (traçabilité).

---

## Optionnel — brancher un générateur de prompt

Par défaut, le skill **construit lui-même** le prompt image (phase 2) : un paragraphe descriptif en anglais couvrant sujet, action, composition, cadrage, arrière-plan, éclairage, palette, style, niveau de détail et ambiance. C'est **autosuffisant**, sans aucune dépendance externe.

Si vous disposez d'un **skill dédié à la génération de prompts** (un « prompt-generator » — le vôtre, celui d'un tiers, ou fait maison), vous pouvez le brancher pour obtenir des prompts plus élaborés ou spécialisés (respect d'une charte de marque, contraintes fines, bibliothèque de styles/références) :

1. Installez votre skill de génération de prompt dans `~/.claude/skills/`.
2. En phase 2, **à la place** de la méthode intégrée, Claude invoque ce skill avec le cadrage (sujet, usage, style, contraintes, ratio cible, éventuelle photo de référence), puis récupère le prompt produit dans `IMAGE_PROMPT`.

Le reste du pipeline (délégation à Codex, vérification sur disque, sidecars, déclinaisons multi-formats) est **strictement identique**. Le générateur de prompt n'est qu'une **source de prompt alternative**, jamais une obligation : sans lui, le skill fonctionne parfaitement.

> ℹ️ La version d'origine de ce skill, chez son auteur, s'appuie sur un générateur de prompt personnel. Cette version partagée en est **volontairement affranchie** pour rester autonome et installable sans dépendance.

## Licence & crédit

**Usage libre** — vous pouvez utiliser, modifier et partager ce skill. **Le crédit à Jérémy Santos (nom + liens) doit rester** dans le skill partagé et être affiché à l'installation. Voir [`LICENSE`](./LICENSE).

Une question, une idée, un projet ? **Contact :**
- LinkedIn : https://www.linkedin.com/in/jeremy-santos-seo/
- Site : https://www.jeremy-santos.com/
- Occirank : https://occirank.fr/
