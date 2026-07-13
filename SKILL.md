---
name: codex-image-gen
description: Génère toute image via Codex CLI et son outil image_gen, construit un prompt image détaillé, puis range le résultat dans le dossier de sortie configuré. Utilise ce skill dès que l'utilisateur demande une image, un visuel, une illustration, un logo, une bannière, une miniature, une vignette, une couverture, un mockup, un rendu, une photo générée ou toute variante d'image, même s'il ne mentionne ni Codex ni gpt-image-2. Il couvre un catalogue de typologies : site web (hero, og:image, favicon, section, carte, arrière-plan, icône), réseaux sociaux (bannière/avatar LinkedIn, post/story/carrousel Instagram, couverture Facebook, bannière X, miniature/bannière YouTube, couverture TikTok, épingle Pinterest, Twitch, Discord, Google Business), publicité (Google Display, Meta Ads, LinkedIn Ads), email, e-commerce, print et documents. Il gère les zones sûres, les déclinaisons multi-formats depuis un master unique, les dérivés WebP/AVIF, les budgets de poids et l'alt SEO. Remplace tout outil d'image implicite.
---

# Codex Image Gen

Pipeline de génération d'images déléguée à Codex CLI. Chemin nominal : l'outil de génération d'image NATIF de Codex (`image_gen`, exposé sous la session ChatGPT), qui fonctionne sans clé API. Prompt image construit directement selon la méthode intégrée (phase 2) — ou, en option, via un skill de génération de prompt si l'environnement en fournit un. Nommage normalisé, rangement déterministe. Une photo de référence peut être passée à Codex (`-i`) pour une génération guidée : préserver un visage, un produit, une identité.

## Principe directeur

Claude ne génère jamais l'image lui-même et n'appelle aucun outil d'image côté Claude. La génération se fait TOUJOURS dans Codex. Claude orchestre :

1. Il vérifie l'environnement (phase bloquante).
2. Il construit le prompt image selon la méthode intégrée (phase 2), ou via un skill de génération de prompt si l'environnement en fournit un.
3. Il délègue la génération à Codex CLI, qui produit l'image avec son outil `image_gen` natif (chemin nominal, sans clé API) ou, en option explicitement choisie par l'utilisateur, via l'API Images avec le modèle `gpt-image-2` contrôlable (variante clé API).
4. Il vérifie le fichier produit, écrit les sidecars, et rend le chemin final.

Si une étape échoue, Claude s'arrête et le dit. Aucun repli silencieux sur un autre outil côté Claude, ni sur un autre dossier. Le choix du moteur (image_gen vs clé API) est constaté ou décidé par l'utilisateur, jamais basculé en douce vers un mode payant.

---

## Configuration

Bloc modifiable sans toucher à la logique.

```yaml
# Valeurs chargées depuis ~/.codex-image/config (créé à l'onboarding, phase 0 ci-dessous).
# Défauts si la config est absente :
IMAGE_ROOT: "~/Pictures/Codex Images"   # dossier de sortie, choisi à l'installation
IMAGE_ENGINE: "image_gen"      # image_gen (natif Codex, défaut, sans clé) | images_api (clé OpenAI, gpt-image-2 contrôlable)
MODEL: "gpt-image-2"           # utilisé UNIQUEMENT en variante images_api
DEFAULT_SIZE: "1024x1024"      # format par défaut quand aucun signal ; choisi à l'installation
SLUG_IDENTITY: ""              # préfixe identité optionnel pour les slugs de portraits perso ; choisi à l'installation
DEFAULT_FORMAT: "png"
DEFAULT_N: 1
SLUG_MAX_WORDS: 6
SLUG_MAX_CHARS: 60
COLLISION_STRATEGY: "version"   # version => -v2, -v3 ; timestamp => -20260711-143052
CODEX_SANDBOX: "workspace-write"
CODEX_NETWORK: true
CODEX_TIMEOUT_SECONDS: 300
CODEX_SKIP_GIT_CHECK: true      # IMAGE_ROOT et /tmp ne sont pas des repos git : --skip-git-repo-check obligatoire
CODEX_PROMPT_VIA_STDIN: true    # le prompt passe par stdin, sinon -i (variadic) l'avale comme un fichier image
REFERENCE_ALLOWED: true         # une photo de référence peut être passée via -i pour une génération guidée (visage, produit)

# Mode web
WEB_MODE: "auto"                       # auto | on | off
WEB_ASSETS_DIR: "public/images"        # relatif à la racine du projet web, ajusté par découverte
WEB_DERIVATIVES: ["webp", "avif"]      # formats dérivés générés en post-traitement
WEB_RESPONSIVE_WIDTHS: [480, 768, 1280, 1920]
WEB_KEEP_MASTER_PNG: true              # le master PNG reste dans IMAGE_ROOT, jamais dans le repo
WEB_WEIGHT_BUDGET_KB:
  hero: 200
  section: 120
  card: 80
  og: 150
  avatar: 40
WEB_EMIT_SNIPPET: true                 # produit un bloc <picture> prêt à coller
WEB_ALT_TEXT: true                     # texte alternatif SEO obligatoire

# Mode social et déclinaisons
SOCIAL_EXPORTS_DIR: "exports"          # sous-dossier de <slug>/ dans IMAGE_ROOT
EXPORT_PHOTO_FORMAT: "jpg"             # photo et rendu réaliste vers les plateformes
EXPORT_PHOTO_QUALITY: 88
EXPORT_FLAT_FORMAT: "png"              # aplats, logos, pictos, transparence
EXPORT_MAX_KB: 2000                    # plafond dur imposé par plusieurs plateformes
UPSCALE_POLICY: "lanczos"              # lanczos | none | external
UPSCALE_MAX_FACTOR: 2.0                # au-delà, signaler la perte de qualité
CAPABILITIES_CACHE: "~/.codex-image/capabilities.json"
```

---

## Onboarding — personnalisation au premier lancement

Avant la phase 0, vérifier la présence de la configuration utilisateur. Elle n'existe qu'après un premier passage d'onboarding.

```bash
CONFIG="${HOME}/.codex-image/config"
[ -f "$CONFIG" ] && cat "$CONFIG" || echo "CONFIG_MISSING"
```

### Si `CONFIG_MISSING` (tout premier lancement sur cette machine)

Claude DOIT, avant toute autre action et avant toute génération :

1. **Afficher le crédit d'auteur, une seule fois, tel quel :**

   > 🎨 **Codex Image Gen** — skill créé et partagé par **Jérémy Santos**.
   > Pour en savoir plus, échanger ou me contacter :
   > • LinkedIn : https://www.linkedin.com/in/jeremy-santos-seo/
   > • Site : https://www.jeremy-santos.com/
   > • Occirank : https://occirank.fr/

2. **Poser les questions de personnalisation** (via `AskUserQuestion` ou en clair), avec les défauts proposés :
   - **Dossier de sortie** des images générées. Défaut : `~/Pictures/Codex Images`.
   - **Moteur préféré** : `image_gen` natif de Codex (défaut, sans clé API) ou `images_api` (clé OpenAI, `gpt-image-2` contrôlable). Préciser que le moteur réellement disponible est de toute façon confirmé par le sondage 0.6.
   - **Format par défaut** quand la demande ne donne aucun signal : carré `1024x1024` (défaut), portrait `1024x1536`, ou paysage `1536x1024`.
   - **Identité pour les slugs** (optionnel) : un prénom ou identifiant utilisé comme préfixe des slugs de portraits personnels (ex. `alex-…`). Laisser vide pour des slugs qui décrivent seulement le sujet.

3. **Écrire la config** (ne jamais y stocker de clé API) :

```bash
mkdir -p "${HOME}/.codex-image"
cat > "${HOME}/.codex-image/config" <<EOF
IMAGE_ROOT="${REP_DOSSIER:-$HOME/Pictures/Codex Images}"
IMAGE_ENGINE="${REP_MOTEUR:-image_gen}"
DEFAULT_SIZE="${REP_FORMAT:-1024x1024}"
SLUG_IDENTITY="${REP_IDENTITE:-}"
ONBOARDED_AT="$(date -u +%Y-%m-%dT%H:%M:%SZ)"
EOF
```

### Aux lancements suivants

`CONFIG` existe : le lire au début (`source "$CONFIG"` ou parse), NE PAS réafficher le crédit, NE PAS reposer les questions. Toutes les variables `IMAGE_ROOT`, `IMAGE_ENGINE`, `DEFAULT_SIZE`, `SLUG_IDENTITY` utilisées dans la suite du skill proviennent de cette config. Un utilisateur peut relancer l'onboarding en supprimant `~/.codex-image/config`.

---

## Phase 0 : découverte bloquante

Exécuter ces vérifications AVANT toute autre action. Aucune génération, aucun prompt, aucune création de dossier tant que la phase 0 n'est pas verte.

```bash
# 0.1 Codex CLI présent
command -v codex >/dev/null 2>&1 && codex --version || echo "CODEX_MISSING"

# 0.2 Mode d'authentification (ne JAMAIS afficher le contenu des jetons ni d'une clé)
if [ -f "${HOME}/.codex/auth.json" ]; then
  python3 - <<'PY'
import json, os
p = os.path.expanduser("~/.codex/auth.json")
d = json.load(open(p))
keys = set(d.keys())
if d.get("tokens") or "id_token" in str(keys) or d.get("OPENAI_API_KEY") in (None, ""):
    print("AUTH_MODE=chatgpt")
else:
    print("AUTH_MODE=api_key_in_auth_json")
PY
else
  echo "AUTH_FILE_MISSING"
fi
codex login status 2>/dev/null || echo "LOGIN_STATUS_UNAVAILABLE"
[ -n "${OPENAI_API_KEY:-}" ] && echo "ENV_API_KEY=present" || echo "ENV_API_KEY=absent"

# 0.3 Flags supportés par la version installée
codex exec --help 2>&1 | head -40

# 0.4 Racine images accessible en écriture
mkdir -p "$IMAGE_ROOT" && [ -w "$IMAGE_ROOT" ] && echo "IMAGE_ROOT: OK" || echo "IMAGE_ROOT: NOT_WRITABLE"
```

Conditions de sortie :

| Résultat | Action |
|---|---|
| `CODEX_MISSING` | STOP. Indiquer à l'utilisateur d'installer Codex CLI (`npm i -g @openai/codex` ou `brew install codex`), puis attendre. |
| `AUTH_MODE=chatgpt` | Mode nominal sur cette machine. Codex est authentifié via l'abonnement ChatGPT. NE PAS demander de clé API. NE PAS exiger `OPENAI_API_KEY`. Passer à la résolution du chemin de génération (phase 0.6). |
| `AUTH_FILE_MISSING` et `ENV_API_KEY=absent` | STOP. Demander à l'utilisateur de lancer `codex login` dans son terminal. Ne jamais lui demander de coller une clé ou un jeton dans le chat. |
| `AUTH_MODE=api_key_in_auth_json` ou `ENV_API_KEY=present` | Mode clé API. Ne jamais afficher, logger, ni écrire la clé. |
| `--cd`, `--sandbox` ou `-c` absents du `--help` | Adapter la commande aux flags réellement disponibles, et signaler l'adaptation dans le rapport final. Ne jamais inventer un flag. |
| `IMAGE_ROOT: NOT_WRITABLE` | STOP. Signaler le problème de droits. |

Règle d'or sur l'authentification : le mode est CONSTATÉ, jamais supposé. Le skill ne réclame une clé API que si aucune session d'abonnement n'est active. Et il ne bascule JAMAIS de l'abonnement vers une clé API de son propre chef : ce basculement change le mode de facturation, il appartient à l'utilisateur seul.

### 0.5 Détection du contexte web

Si `WEB_MODE: auto`, exécuter cette découverte AVANT la phase 1. Ne jamais supposer l'arborescence du projet : la constater.

```bash
# Le répertoire courant est-il un projet web ?
ls -1 package.json index.html astro.config.* next.config.* nuxt.config.* vite.config.* \
      svelte.config.* gatsby-config.* _config.yml composer.json 2>/dev/null

# Où vivent les assets statiques ?
for d in public/images public/img public/assets static/images src/assets/images \
         assets/images app/images wp-content/uploads; do
  [ -d "$d" ] && echo "ASSETS_DIR_FOUND=$d"
done

# Outils de post-traitement disponibles
for t in cwebp avifenc magick sips ffmpeg; do
  command -v "$t" >/dev/null 2>&1 && echo "TOOL_OK=$t" || echo "TOOL_MISSING=$t"
done
python3 -c "import PIL; print('PILLOW_OK', PIL.__version__)" 2>/dev/null || echo "PILLOW_MISSING"
```

Le mode web s'active si l'une de ces conditions est vraie :
- un fichier de configuration de framework web ou un `index.html` est présent à la racine courante ;
- l'utilisateur emploie un vocabulaire web : hero, header, bannière, og:image, favicon, landing, section, carte, CTA, above the fold, site, page ;
- l'utilisateur mentionne un projet web identifié dans la conversation.

Si aucun outil de conversion n'est disponible (`cwebp`, `magick`, `sips`, Pillow tous absents), ne pas bloquer : générer le master PNG, sauter les dérivés, et le signaler explicitement dans le rapport final avec la commande d'installation suggérée (`brew install webp imagemagick`). Sur macOS, `sips` est toujours présent nativement et suffit pour le redimensionnement.

Si aucun dossier d'assets n'est trouvé alors que le mode web est actif, poser UNE question : « Où déposer les assets : `public/images/` (défaut) ou un autre chemin ? »

### 0.6 Découverte des capacités du modèle

Règle fondatrice : les tailles natives du moteur d'image ne sont JAMAIS supposées, jamais codées en dur, jamais déduites de la documentation d'un modèle antérieur. Elles sont découvertes une fois, mises en cache, et relues ensuite.

La même règle vaut pour le CHEMIN DE GÉNÉRATION. Une authentification par abonnement ChatGPT et une authentification par clé API ne donnent pas forcément accès aux mêmes surfaces. Une session d'abonnement autorise Codex à travailler, ce qui ne garantit pas mécaniquement un accès direct à l'endpoint Images de la plateforme. Le skill ne tranche pas cette question par supposition : il la sonde une fois, sur la machine réelle, et met le résultat en cache.

```bash
CACHE="${HOME}/.codex-image/capabilities.json"
mkdir -p "$(dirname "$CACHE")"
[ -f "$CACHE" ] && cat "$CACHE" || echo "CAPABILITIES_UNKNOWN"
```

Si le cache est absent ou vieux de plus de 30 jours, lancer le sondage. Le sondage est une génération minimale, jetable, écrite dans `/tmp`, qui répond à trois questions dans cet ordre :

1. **Chemin de génération.** Sous l'authentification active, par quel moyen Codex peut-il produire une image ? Tenter, dans l'ordre :
   - `image_gen` : l'outil de génération d'image NATIF de Codex, exposé sous la session ChatGPT. Chemin nominal, sans clé API. Le modèle exact n'est pas nommable, mais c'est l'outil de Codex, contrôlé et explicite, pas un outil implicite côté Claude. Il accepte une photo de référence en entrée (`-i`) pour une génération guidée.
   - `images_api` : appel direct à l'endpoint Images avec le modèle `gpt-image-2` explicitement nommé, si et seulement si une clé API est disponible dans l'environnement. À privilégier quand l'utilisateur exige le contrôle strict du modèle.
   - `unavailable` : ni outil natif ni clé. Cas rare.
2. **Tailles natives.** Quelles tailles passent réellement.
3. **Transparence.** Le fond transparent est-il supporté.

Résultat écrit dans le cache :

```json
{
  "engine": "image_gen",
  "auth_mode": "chatgpt",
  "image_path": "image_gen",
  "reference_supported": true,
  "native_sizes": ["1024x1024", "1024x1536", "1536x1024"],
  "max_long_edge": 1536,
  "supports_transparency": true,
  "probed_at": "2026-07-11T14:30:52+02:00"
}
```

Conditions de sortie du sondage :

| `image_path` | Action |
|---|---|
| `image_gen` | Mode nominal. Toute génération passe par l'outil natif de Codex sous la session ChatGPT. Aucune clé API n'est requise, ni demandée, ni mentionnée. Supporte une photo de référence via `-i`. |
| `images_api` | Génération par appel direct à l'endpoint Images avec `gpt-image-2`, clé présente dans l'environnement. Utilisé quand l'utilisateur exige le contrôle strict du modèle. |
| `unavailable` | STOP. Expliquer factuellement : ni l'outil natif ni une clé API ne permettent de générer. Exposer les options à l'utilisateur, sans en choisir une : réparer/relancer la session Codex, ou configurer une clé API en local (change la facturation). Attendre sa décision. NE JAMAIS basculer seul vers un mode payant. NE JAMAIS retomber sur un outil d'image côté Claude. |

Note historique : le contrat d'origine du skill exigeait `gpt-image-2` explicitement nommé et refusait l'outil natif. Sur une machine authentifiée par abonnement ChatGPT sans clé API, cette exigence mène à un STOP systématique. Le chemin nominal est donc l'outil `image_gen` de Codex ; la variante `gpt-image-2` par clé API reste disponible pour qui veut le contrôle strict du modèle.

Tout le catalogue de typologies ci-dessous raisonne en ratios, pas en pixels absolus. La taille de génération réelle est toujours résolue à l'exécution comme « la taille native du cache dont le ratio est le plus proche du ratio cible ». Si le cache révèle des tailles natives plus grandes ou plus nombreuses que prévu, le pipeline en profite automatiquement, sans modifier ce fichier.

### Politique d'upscale

Si la cible finale dépasse `max_long_edge`, un agrandissement est nécessaire. Il n'est jamais silencieux.

| Facteur d'agrandissement | Comportement |
|---|---|
| Jusqu'à 1,3x | Agrandissement Lanczos, aucune mention nécessaire |
| De 1,3x à 2,0x | Agrandissement Lanczos, mention dans le rapport |
| Au-delà de 2,0x | STOP avant livraison. Signaler la perte de qualité, proposer un upscaler dédié (Magnific, Real-ESRGAN) ou une cible de résolution revue à la baisse. Ne jamais livrer un flou en le présentant comme du 300 dpi. |

Conséquence directe : les cibles print (A4 à 300 dpi, packshot e-commerce 2000 pixels) ne sont PAS atteignables nativement. Elles sont traitées dans la famille `print`, avec l'avertissement correspondant.

---

## Phase 1 : cadrage de la demande

Analyser la demande utilisateur et en extraire, dans un bloc `<scoping>` interne :

1. **Sujet** : quoi, qui, où, quelle action.
2. **Usage cible** : post social, bannière, miniature, affiche, illustration d'article, mockup, avatar, etc.
3. **Style** : photo réaliste, illustration vectorielle, 3D, aquarelle, pixel art, style de marque, etc.
4. **Contraintes de marque** : palette, logo, typographie, si mentionnées.
5. **Texte dans l'image** : oui ou non, et le libellé exact si oui.

### Détermination du format (dérivée du contexte, pas d'une question)

| Signal dans la demande | Taille |
|---|---|
| Post Instagram / LinkedIn carré, avatar, icône, vignette carrée | `1024x1024` |
| Bannière, en-tête LinkedIn, miniature YouTube, hero, couverture d'article, paysage explicite | `1536x1024` |
| Story, reel, affiche, couverture de livre, portrait explicite, format vertical | `1024x1536` |
| Aucun signal | `1024x1024` (défaut) |

Si l'utilisateur impose un ratio non supporté par l'API, prendre la taille supportée la plus proche et le mentionner explicitement dans le rapport final. Ne jamais forcer un ratio inventé.

### Taxonomie des assets web (mode web actif)

Le type d'asset détermine la taille de génération, le recadrage final, le format de livraison et le budget de poids. Le moteur d'image ne produit que ses tailles natives : toute cible non native est obtenue par recadrage ou redimensionnement en post-traitement, jamais en demandant une taille inventée.

| Type d'asset | Signaux dans la demande | Taille générée | Cible finale | Format | Budget |
|---|---|---|---|---|---|
| `hero` | hero, header, bannière principale, above the fold, image d'accueil | `1536x1024` | 1920 / 1280 / 768 / 480 de large | WebP + AVIF, fallback PNG | 200 Ko |
| `section` | illustration de section, visuel de bloc, image de feature | `1536x1024` ou `1024x1024` | 1280 / 768 / 480 | WebP + AVIF | 120 Ko |
| `card` | vignette, carte, miniature de blog, item de grille | `1024x1024` | 768 / 480 | WebP | 80 Ko |
| `og` | og:image, partage social, aperçu Twitter, LinkedIn preview | `1536x1024` | recadrage centré `1200x630` | PNG ou JPEG (WebP mal supporté par certains crawlers) | 150 Ko |
| `favicon` | favicon, icône de site, app icon | `1024x1024`, marges généreuses, fond transparent ou uni | 512, 192, 180, 32, 16 | PNG, plus `.ico` si demandé | sans objet |
| `avatar` | photo de témoignage, portrait d'équipe, avatar | `1024x1024` | 128 / 64, recadrage carré centré | WebP | 40 Ko |
| `background` | fond, texture, motif, pattern, dégradé | `1536x1024` | 1920 | WebP, qualité basse acceptée | 150 Ko |
| `icon` | pictogramme, icône de feature | `1024x1024`, fond transparent | 128 / 64 | PNG avec alpha | 20 Ko |
| `mockup` | mockup produit, capture stylisée, device shot | `1536x1024` | 1280 / 768 | WebP | 150 Ko |

Le type d'asset est stocké dans `metadata.json` sous la clé `web_asset_type` et sert de préfixe au slug : `hero-cabinet-avocat-toulouse`, `og-cabinet-avocat-toulouse`.

### Cohérence visuelle du site

Un site est une série d'images, pas une image isolée. À la première génération d'un projet web donné, créer un fichier de direction artistique :

```
<racine du projet>/.codex-image/style-guide.txt
```

Il contient, en anglais, un paragraphe unique décrivant la direction artistique commune : style de rendu, palette exacte en hexadécimal, éclairage, traitement des ombres, niveau de détail, ambiance, présence ou non de personnes. Ce paragraphe est ensuite préfixé à CHAQUE prompt image du projet, avant la partie spécifique à l'asset.

À la génération suivante dans le même projet, lire ce fichier au lieu d'improviser une nouvelle direction. S'il n'existe pas, le construire à partir de la charte du site : lire `tailwind.config.*`, `:root { --... }` dans le CSS principal, ou le fichier de tokens s'il existe, pour récupérer la palette réelle. Ne jamais inventer une palette si elle est lisible dans le code.

Si l'utilisateur demande une image dont le style contredit le `style-guide.txt`, le signaler en une phrase et demander s'il faut faire une exception ou mettre à jour le guide.

Si le sujet est ambigu au point que deux images radicalement différentes seraient également valides, poser UNE question de clarification, puis reprendre. Sinon, avancer avec des choix explicites et les annoncer.

### Catalogue des typologies

Ce catalogue est la table de vérité du skill. Chaque ligne définit : le ratio cible, la cible finale en pixels, la zone sûre à respecter dans la composition, et le format de livraison.

Lecture obligatoire de la colonne « Ratio » : la taille de génération n'est pas dans ces tables. Elle est résolue à l'exécution en prenant, dans le cache de capacités (phase 0.6), la taille native dont le ratio est le plus proche du ratio cible. Le recadrage vient ensuite.

#### Famille `identite` : avatars, logos, icônes

| Code | Usage | Ratio | Cible | Zone sûre | Livraison |
|---|---|---|---|---|---|
| `avatar-li` | Photo de profil LinkedIn | 1:1 | 800x800 | Sujet dans le cercle inscrit, marge de 12 pour cent : l'affichage est circulaire | JPG |
| `avatar-ig` | Photo de profil Instagram | 1:1 | 640x640 | Cercle inscrit, lisible à 32 pixels | JPG |
| `avatar-fb` | Photo de profil Facebook | 1:1 | 720x720 | Cercle inscrit | JPG |
| `avatar-x` | Photo de profil X | 1:1 | 400x400 | Cercle inscrit | JPG |
| `avatar-yt` | Photo de profil YouTube | 1:1 | 800x800 | Cercle inscrit | PNG |
| `avatar-generic` | Avatar, portrait d'équipe, témoignage | 1:1 | 512x512 | Cercle inscrit | WebP |
| `logo` | Logo, marque | 1:1 | 1024x1024 | Marge de 15 pour cent, fond transparent | PNG alpha |
| `icon` | Pictogramme, icône de feature | 1:1 | 512x512 | Lisible à 32 pixels, formes épaisses | PNG alpha |
| `favicon` | Favicon de site | 1:1 | 512 / 192 / 180 / 32 / 16 | Un seul symbole, aucune finesse | PNG + ICO |

Règle des avatars : tous les réseaux affichent la photo de profil en cercle. Un sujet cadré au bord des angles sera amputé. Le prompt doit imposer un sujet centré avec de la marge.

#### Famille `social-linkedin`

| Code | Usage | Ratio | Cible | Zone sûre | Livraison |
|---|---|---|---|---|---|
| `li-banner-profil` | Bannière de profil personnel | 4:1 | 1584x396 | Le quart inférieur gauche est masqué par l'avatar sur desktop, et les bords sont rognés sur mobile. Sujet dans la bande centrale droite. | JPG |
| `li-banner-page` | Bannière de page entreprise | ~6:1 | 1128x191 | Bande ultra panoramique, aucun détail fin ne survit | JPG |
| `li-logo-page` | Logo de page entreprise | 1:1 | 300x300 | Marge de 15 pour cent | PNG |
| `li-post-carre` | Post carré | 1:1 | 1200x1200 | Sujet centré, le fil rogne peu | JPG |
| `li-post-paysage` | Post paysage, partage de lien | 1.91:1 | 1200x627 | Sujet dans les 80 pour cent centraux | JPG |
| `li-post-portrait` | Post portrait, meilleure emprise dans le fil | 4:5 | 1080x1350 | Sujet centré haut | JPG |
| `li-carrousel` | Planche de carrousel PDF | 4:5 | 1080x1350 | Marge basse de 15 pour cent pour la pagination | PNG |
| `li-article-cover` | Couverture d'article LinkedIn | 1.91:1 | 1200x644 | Bande centrale | JPG |

#### Famille `social-instagram`

| Code | Usage | Ratio | Cible | Zone sûre | Livraison |
|---|---|---|---|---|---|
| `ig-post-carre` | Post carré | 1:1 | 1080x1080 | Sujet centré | JPG |
| `ig-post-portrait` | Post portrait, format recommandé | 4:5 | 1080x1350 | Sujet centré, la grille de profil rogne en carré centré | JPG |
| `ig-post-paysage` | Post paysage | 1.91:1 | 1080x566 | Peu d'emprise dans le fil, à éviter sauf demande | JPG |
| `ig-story` | Story | 9:16 | 1080x1920 | Bandes de 250 pixels en haut et 300 pixels en bas réservées à l'interface. Aucun élément clé dedans. | JPG |
| `ig-reel-cover` | Couverture de Reel | 9:16 | 1080x1920 | Le sujet doit tenir dans le carré central 1080x1080 : c'est ce qui s'affiche dans la grille de profil | JPG |
| `ig-carrousel` | Planche de carrousel | 4:5 | 1080x1350 | Cohérence de série obligatoire entre les planches | JPG |

#### Famille `social-facebook`

| Code | Usage | Ratio | Cible | Zone sûre | Livraison |
|---|---|---|---|---|---|
| `fb-cover` | Couverture de page | ~2.63:1 | 1640x624 | Le rognage diffère entre desktop et mobile : garder le sujet dans le rectangle central 1200x450 | JPG |
| `fb-post` | Post partagé, aperçu de lien | 1.91:1 | 1200x630 | Bande centrale | JPG |
| `fb-post-carre` | Post carré | 1:1 | 1080x1080 | Sujet centré | JPG |
| `fb-story` | Story | 9:16 | 1080x1920 | Bandes d'interface haut et bas | JPG |
| `fb-event` | Couverture d'événement | ~1.91:1 | 1920x1005 | Bande centrale | JPG |

#### Famille `social-x`, `social-youtube`, `social-tiktok`, `social-pinterest`, autres

| Code | Usage | Ratio | Cible | Zone sûre | Livraison |
|---|---|---|---|---|---|
| `x-banner` | Bannière de profil X | 3:1 | 1500x500 | L'avatar masque le coin inférieur gauche | JPG |
| `x-post` | Image de post X | 16:9 | 1600x900 | Bande centrale | JPG |
| `yt-thumb` | Miniature YouTube | 16:9 | 1280x720 | Sujet à gauche ou au centre : le badge de durée occupe le coin inférieur droit. Plafond dur de 2 Mo. | JPG |
| `yt-banner` | Bannière de chaîne | 16:9 | 2560x1440 | Seul le rectangle central 1546x423 est visible sur tous les écrans. Tout ce qui compte doit y tenir. | JPG |
| `yt-short-cover` | Couverture de Short | 9:16 | 1080x1920 | Bandes d'interface | JPG |
| `tt-cover` | Couverture TikTok | 9:16 | 1080x1920 | Bandes d'interface, colonne d'icônes à droite sur 200 pixels | JPG |
| `pin-standard` | Épingle Pinterest | 2:3 | 1000x1500 | Format vertical natif, le plus performant | JPG |
| `pin-longue` | Épingle longue | 1:2.1 | 1000x2100 | Découpable en sections lisibles | JPG |
| `threads-post` | Post Threads | 4:5 | 1080x1350 | Sujet centré | JPG |
| `twitch-banner` | Bannière de profil Twitch | 5:2 | 1200x480 | Bande centrale | JPG |
| `discord-banner` | Bannière de serveur Discord | 16:9 | 960x540 | Bande centrale | PNG |
| `gbp-cover` | Photo de couverture Google Business | 16:9 | 1024x576 | Bande centrale | JPG |

#### Famille `ads`

| Code | Usage | Ratio | Cible | Zone sûre | Livraison |
|---|---|---|---|---|---|
| `ads-google-paysage` | Google Responsive Display, paysage | 1.91:1 | 1200x628 | Aucun texte gravé : le texte est un champ de l'annonce | JPG |
| `ads-google-carre` | Google Responsive Display, carré | 1:1 | 1200x1200 | Idem | JPG |
| `ads-google-portrait` | Google Responsive Display, portrait | 4:5 | 960x1200 | Idem | JPG |
| `ads-google-logo` | Logo d'annonce | 1:1 et 4:1 | 1200x1200 et 1200x300 | Fond uni ou transparent | PNG |
| `ads-meta-feed` | Meta Ads, fil | 1:1 ou 4:5 | 1080x1080 ou 1080x1350 | Meta pénalise historiquement les images trop chargées en texte : viser zéro texte gravé | JPG |
| `ads-meta-story` | Meta Ads, story | 9:16 | 1080x1920 | Bandes d'interface | JPG |
| `ads-linkedin` | LinkedIn Ads, image unique | 1.91:1 | 1200x627 | Bande centrale | JPG |

#### Famille `web`

Voir la table dédiée plus haut : `hero`, `section`, `card`, `og`, `favicon`, `avatar`, `background`, `icon`, `mockup`.

#### Famille `email`

| Code | Usage | Ratio | Cible | Zone sûre | Livraison |
|---|---|---|---|---|---|
| `mail-header` | En-tête de newsletter | 3:1 | 1200x400, affiché sur 600 | Densité 2x pour les écrans Retina. Poids serré : les clients mail sont lents. | JPG, moins de 100 Ko |
| `mail-hero` | Visuel principal de newsletter | 1.91:1 | 1200x628 | L'image doit rester compréhensible si le client mail bloque les images : prévoir un alt utile | JPG |

#### Famille `ecommerce`

| Code | Usage | Ratio | Cible | Zone sûre | Livraison |
|---|---|---|---|---|---|
| `ecom-packshot` | Fiche produit, fond blanc | 1:1 | 2000x2000 | Produit occupant 85 pour cent du cadre, fond blanc pur. Cible au-dessus de la résolution native : upscale requis, avertissement obligatoire. | JPG ou PNG |
| `ecom-lifestyle` | Produit en situation | 1:1 ou 4:5 | 1600x1600 | Produit identifiable, contexte crédible | JPG |
| `ecom-banniere` | Bannière de catégorie | 3:1 | 1800x600 | Zone calme pour le titre en HTML | WebP |

#### Famille `print` et `document`

| Code | Usage | Ratio | Cible | Zone sûre | Livraison |
|---|---|---|---|---|---|
| `doc-slide` | Visuel de slide 16:9 | 16:9 | 1920x1080 | Zone calme pour le titre | PNG |
| `doc-cover-ebook` | Couverture d'ebook | 1:1.6 | 1600x2560 | Marges de 10 pour cent, upscale requis | JPG |
| `doc-cover-livre-blanc` | Couverture de livre blanc A4 | 1:1.414 | 2480x3508 à 300 dpi | Résolution native insuffisante : upscale supérieur à 2x. STOP et avertissement selon la politique d'upscale. | PNG |
| `print-flyer` | Flyer A4 | 1:1.414 | 2480x3508 | Idem, plus 3 mm de fond perdu à prévoir. Le modèle ne gère pas les fonds perdus : prévoir une composition avec marge sacrifiable. | PNG |

### Règle de composition inversée

Le prompt est écrit en connaissance du recadrage final, jamais l'inverse. Une bannière LinkedIn 4:1 générée depuis une image 3:2 perd les deux tiers de sa hauteur : si le sujet est composé pour un cadre 3:2, il sera décapité.

Le prompt (phase 2) doit donc toujours contenir la contrainte de composition dérivée du type :

| Ratio cible | Contrainte injectée dans le brief |
|---|---|
| Ultra panoramique (3:1 à 6:1) | Composition en bande horizontale, sujet dans le tiers médian de la hauteur, ciel et sol sacrifiables, aucun détail vital en haut ni en bas |
| Paysage (16:9, 1.91:1) | Sujet dans les 80 pour cent centraux, marges latérales sacrifiables |
| Carré | Sujet centré, composition radiale |
| Portrait (4:5, 2:3) | Sujet vertical, tête dans le tiers supérieur |
| Vertical plein écran (9:16) | Sujet dans la bande centrale verticale, 250 pixels du haut et 300 pixels du bas neutres, sans élément vital |
| Cercle (avatar) | Sujet centré dans un cercle inscrit, marge de 12 pour cent tout autour, arrière-plan simple |

### Règle du texte, par famille

| Famille | Texte gravé dans l'image |
|---|---|
| `web`, `ads`, `email`, `ecommerce` | INTERDIT. Le texte se fait en HTML ou dans les champs de l'annonce. Un texte gravé casse le SEO, l'accessibilité, la traduction et le test A/B. |
| `social` hors miniature | Fortement déconseillé. Proposer une surcouche texte dans l'outil de publication. |
| `yt-thumb`, `pin-standard` | Toléré si l'utilisateur fournit le libellé EXACT, court, de 3 à 5 mots. Avertir que les modèles d'image rendent le texte de manière imparfaite, et vérifier visuellement le résultat avant livraison. |
| `identite` | INTERDIT sauf si le logo demandé est un logotype, auquel cas le libellé exact est obligatoire et le rendu doit être contrôlé caractère par caractère. |



### Génération du slug

Règles strictes :
- ASCII strict, minuscules, accents supprimés (`é` devient `e`, `ç` devient `c`).
- Séparateur : tiret simple. Aucun espace, underscore, apostrophe, point, accent, majuscule.
- Contenu : le sujet, pas la commande. `lion-mafieux-savane-cigare`, pas `image-de-lion`.
- 3 à 6 mots, 60 caractères maximum.
- Pas de date dans le slug (elle vit dans `metadata.json`).

Le slug décrit le SUJET, pas le format. Le format vit dans le nom des exports, pas dans celui du dossier :

```
Image Codex/
└── avocate-toulouse-cabinet-lumineux/          <- sujet
    ├── avocate-toulouse-cabinet-lumineux.png   <- master
    ├── prompt.txt
    ├── metadata.json
    └── exports/
        ├── li-banner-profil-1584x396.jpg
        ├── li-post-portrait-1080x1350.jpg
        ├── ig-story-1080x1920.jpg
        ├── avatar-li-800x800.jpg
        └── og-1200x630.jpg
```

Nom d'export : `<code-typologie>-<largeur>x<hauteur>.<ext>`. Le code de typologie vient du catalogue. Un même master peut ainsi alimenter dix plateformes sans dupliquer la génération, tant que le ratio cible reste atteignable par recadrage sans amputer le sujet.

Exception : si deux cibles imposent des compositions incompatibles (une bannière 4:1 et une story 9:16 ne peuvent pas venir du même cadrage sans massacre), générer DEUX masters, avec deux slugs distincts suffixés par l'intention : `avocate-toulouse-banniere`, `avocate-toulouse-story`. Le signaler à l'utilisateur en une phrase plutôt que de livrer un recadrage catastrophique.

---

## Phase 2 : construction du prompt image

Construire un prompt image dense, précis, en ANGLAIS, et le conserver tel quel dans la variable `IMAGE_PROMPT`. C'est ce prompt exact qui part chez Codex et qui est archivé dans `prompt.txt`.

Le prompt est un paragraphe concret couvrant, dans cet ordre : sujet principal, action, composition et cadrage (adaptés au ratio cible, cf. règle de composition inversée), arrière-plan, éclairage (direction, intensité, ambiance), palette dominante, style de rendu, niveau de détail, ambiance générale. Il exclut tout texte dans l'image, sauf si un libellé exact est fourni par l'utilisateur. Aucun placeholder, aucune formule vague, pas une simple liste de mots-clés : des phrases descriptives.

Gabarit de raisonnement, à remplir depuis le cadrage de la phase 1 :

> [Style de rendu] of [sujet principal précis] [action / posture], [composition et cadrage adaptés au ratio cible], [arrière-plan], [éclairage : direction, intensité, ambiance], [palette dominante], [niveau de détail], [ambiance générale]. No text, no watermark, no logo. [Si un libellé exact est fourni : l'ajouter entre guillemets.]

Si une photo de référence est utilisée (voir plus bas), le prompt doit en plus ordonner de préserver l'identité du sujet, par exemple « the exact same person shown in the provided reference photograph, preserve identity precisely ».

### Option : brancher un skill de génération de prompt

Si l'environnement fournit un skill dédié à la construction de prompts image (par exemple un `prompt-generator`), vous POUVEZ l'invoquer à la place de la méthode ci-dessus pour obtenir un prompt plus élaboré, puis récupérer son résultat dans `IMAGE_PROMPT`. Ce n'est jamais requis : la méthode intégrée est autosuffisante. Le README explique comment brancher un tel skill.

### Génération guidée par photo de référence

Si l'utilisateur fournit une photo (la sienne, un produit, une identité à préserver), renseigner `REF_PHOTO` avec son chemin absolu ; elle sera passée à Codex via `-i` en phase 4 (variante A, `image_gen`). Le prompt (phase 2) doit alors ordonner de PRÉSERVER fidèlement le sujet de la référence (visage, traits, morphologie, produit) plutôt que d'en inventer un, et le rappeler explicitement, par exemple « the exact same person shown in the provided reference photograph, preserve identity precisely ». La référence prime sur toute description générique du sujet. Vérifier que le fichier existe et est bien une image avant de lancer.

### Brief enrichi en mode web

En mode web, le prompt (phase 2) est complété par ces éléments, qui changent matériellement le rendu :

> Contexte web : cet asset est un `[TYPE_ASSET]` pour la page `[PAGE]` du site `[NOM_SITE]`, secteur `[SECTEUR]`, cible `[AUDIENCE]`.
> Direction artistique imposée : `[CONTENU DE style-guide.txt]`.
> Contraintes techniques :
> - Zone de sécurité : garder le sujet principal dans les 80 pour cent centraux, l'image sera recadrée en responsive et en og:image.
> - Pour un hero : prévoir une zone calme (ciel, mur, dégradé, flou) sur le tiers `[GAUCHE|DROIT]` destinée à recevoir le titre et le CTA, avec un contraste suffisant pour du texte `[CLAIR|SOMBRE]`.
> - Aucun texte, aucun logo, aucune interface, aucun watermark dans l'image. Le texte du site est ajouté en HTML, jamais gravé dans le pixel.
> - Aucun visage reconnaissable de personne réelle, aucune marque déposée visible.
> - Pour une icône ou un logo : fond transparent, forme lisible à 32 pixels.

La règle du texte est stricte : une image de site web ne contient jamais de texte gravé, sauf demande explicite de l'utilisateur avec libellé exact. Un titre gravé dans un pixel est invisible pour Google, intraduisible, illisible pour un lecteur d'écran, et impossible à modifier sans régénérer l'image.

### Texte alternatif

Si `WEB_ALT_TEXT: true`, produire en plus un attribut `alt` en français, de 8 à 16 mots, qui décrit le contenu réel de l'image et non le mot-clé visé. Le stocker dans `metadata.json` sous `alt` et l'injecter dans le snippet HTML. Pas de bourrage de mots-clés, pas de « image de », pas de nom de fichier recyclé.

---

## Phase 3 : préparation du dossier et anticollision

```bash
SLUG="lion-mafieux-savane-cigare"     # issu de la phase 1
TARGET_DIR="$IMAGE_ROOT/${SLUG}"
mkdir -p "${TARGET_DIR}"

REF_PHOTO=""   # chemin absolu d'une photo de référence si l'utilisateur en a fourni une (mode édition guidée, variante A)

# Anticollision : ne JAMAIS écraser
BASE="${SLUG}"
FINAL="${BASE}"
i=2
while [ -e "${TARGET_DIR}/${FINAL}.png" ]; do
  FINAL="${BASE}-v${i}"
  i=$((i+1))
done
echo "FINAL_NAME=${FINAL}"
```

Le dossier porte toujours le slug de base. Les variantes s'empilent dedans : `<slug>.png`, `<slug>-v2.png`, `<slug>-v3.png`.

Arborescence cible :

```
$IMAGE_ROOT/
└── lion-mafieux-savane-cigare/
    ├── lion-mafieux-savane-cigare.png
    ├── lion-mafieux-savane-cigare-v2.png   # si régénération
    ├── prompt.txt
    └── metadata.json
```

---

## Phase 4 : délégation à Codex CLI

L'instruction transmise à Codex dépend du `image_path` résolu en phase 0.6. Ne jamais envoyer l'instruction d'un mode dans l'autre : parler de `OPENAI_API_KEY` à un Codex qui utilise son outil natif le pousse à réclamer une clé dont il n'a pas besoin, et à échouer.

Trois correctifs techniques valent pour TOUTES les variantes (constatés sur `codex-cli` 0.144.1) :

1. **`--skip-git-repo-check`** : `IMAGE_ROOT` (et `/tmp`) ne sont pas des repos git de confiance ; sans ce flag, Codex refuse de démarrer (`Not inside a trusted directory`).
2. **Prompt via `stdin`**, jamais en argument positionnel : le flag `-i/--image` est variadic et avalerait le prompt comme un fichier image (`No prompt provided`). On pipe le prompt : `printf '%s' "$INSTRUCTION" | codex exec ...`.
3. **Photo de référence** (optionnelle) passée via `-i "<chemin>"` pour une génération guidée. Chemin et dossier peuvent contenir un espace : toujours quoter.

### Variante A : `image_path = image_gen` (outil natif, sans clé) — MODE NOMINAL

Codex est connecté via la session ChatGPT. Aucune clé API n'intervient, n'est demandée, ni mentionnée. Codex génère avec son outil `image_gen` natif, qui écrit d'abord dans `~/.codex/generated_images/<session>/…png` puis que l'instruction fait copier dans le répertoire courant.

```bash
# INSTRUCTION assemblée en amont (voir ci-dessous). REF_PHOTO est optionnel.
REF_FLAG=()
[ -n "${REF_PHOTO:-}" ] && REF_FLAG=(-i "${REF_PHOTO}")

printf '%s' "${INSTRUCTION}" | codex exec \
  --cd "${TARGET_DIR}" \
  --skip-git-repo-check \
  --sandbox workspace-write \
  -c sandbox_workspace_write.network_access=true \
  "${REF_FLAG[@]}" \
  > /tmp/codex-gen.log 2>&1
```

Contenu de `INSTRUCTION` (assemblé en shell ; `<SIZE>`, `<FINAL_NAME>`, `<<<IMAGE_PROMPT>>>` substitués avant l'appel) :

```
Génère une image avec ton OUTIL NATIF DE GÉNÉRATION D'IMAGE (image_gen) disponible sous ta session courante, et enregistre-la dans le répertoire courant.

CONTRAT NON NÉGOCIABLE :
- Utilise ton outil image_gen intégré. N'introduis AUCUNE clé API, n'en réclame aucune.
- Si une image de référence est fournie en entrée, tu DOIS l'utiliser comme référence d'identité et la préserver fidèlement (même visage, mêmes traits, même produit) : c'est une édition guidée, pas une réinvention.
- N'utilise aucun autre canal de génération que ton outil image_gen (pas d'appel API brut ici), et aucun autre modèle de substitution.
- Taille : <SIZE> (ou la taille native la plus proche si image_gen ne l'accepte pas). Une seule image.
- Nom du fichier de sortie : <FINAL_NAME>.png dans le répertoire courant. Si image_gen écrit ailleurs (par ex. ~/.codex/generated_images/…), COPIE le fichier vers <FINAL_NAME>.png dans le répertoire courant avec `cp -n` (n'écrase aucun fichier existant).
- N'écris aucun autre fichier persistant dans ce répertoire.
- Vérifie après écriture que le fichier existe, pèse plus de 0 octet, et est bien un PNG (`file`).

PROMPT DE L'IMAGE (la référence faciale, si fournie, prime sur toute description générique du visage) :
<<<IMAGE_PROMPT>>>

RÉPONSE ATTENDUE, exactement ces lignes :
FINAL_PATH=<chemin absolu du fichier écrit>
TOOL=image_gen
STATUS=OK
En cas d'échec :
STATUS=FAILED
ERROR=<message d'erreur brut>
```

### Variante B : `image_path = images_api` (clé API, gpt-image-2 contrôlable) — OPTION

Mode de repli, utilisé uniquement si l'utilisateur l'a explicitement choisi en phase 0.6. Il change le mode de facturation : il n'est jamais activé de la seule initiative du skill.

```bash
# INSTRUCTION = le contrat API ci-dessous, <SIZE>/<FINAL_NAME>/<<<IMAGE_PROMPT>>> substitués.
printf '%s' "${INSTRUCTION}" | codex exec \
  --cd "${TARGET_DIR}" \
  --skip-git-repo-check \
  --sandbox workspace-write \
  -c sandbox_workspace_write.network_access=true \
  > /tmp/codex-gen.log 2>&1
```

Contenu de `INSTRUCTION` :

```
Génère une image via l'API OpenAI Images et enregistre-la dans le répertoire courant.

CONTRAT NON NÉGOCIABLE :
- Moteur : image_gen (natif Codex) exactement. Aucun autre modèle n'est acceptable.
- Interdiction absolue de remplacer le modèle par un autre si gpt-image-2 échoue. Arrête-toi et renvoie l'erreur brute de l'API.
- Endpoint : POST https://api.openai.com/v1/images/generations
- Authentification : variable d'environnement OPENAI_API_KEY. Ne l'affiche jamais, ne l'écris dans aucun fichier, ne la place jamais dans une URL.
- Paramètres : model=gpt-image-2, size=<SIZE>, n=1.
- La réponse contient l'image en base64 (champ b64_json). Décode-la et écris-la sur disque.
- Nom du fichier de sortie : <FINAL_NAME>.png dans le répertoire courant. N'écrase aucun fichier existant.
- N'écris aucun autre fichier persistant dans ce répertoire (les scripts temporaires vont dans /tmp).
- Vérifie après écriture que le fichier existe, pèse plus de 0 octet, et est bien un PNG (`file`).

PROMPT DE L'IMAGE (à transmettre tel quel, sans le reformuler) :
<<<IMAGE_PROMPT>>>

RÉPONSE ATTENDUE, exactement ces lignes :
FINAL_PATH=<chemin absolu du fichier écrit>
MODEL=gpt-image-2
AUTH=api_key
STATUS=OK
En cas d'échec :
STATUS=FAILED
ERROR=<message d'erreur brut de l'API ou du script>
```

Note : l'API `/v1/images/generations` est du texte pur et ne consomme pas de photo de référence. Pour préserver un visage en variante B, utiliser `/v1/images/edits` avec l'image en entrée. Le mode nominal `image_gen` (variante A) gère la référence nativement via `-i`.

Substituer avant l'appel : `<SIZE>`, `<FINAL_NAME>`, `<<<IMAGE_PROMPT>>>`.

Implémentation de référence, valable en variante B uniquement, à fournir à Codex si sa première tentative échoue :

```python
import base64, os, sys, urllib.request, json

payload = json.dumps({
    "model": "gpt-image-2",
    "prompt": PROMPT,
    "size": SIZE,
    "n": 1,
}).encode()

req = urllib.request.Request(
    "https://api.openai.com/v1/images/generations",
    data=payload,
    headers={
        "Authorization": f"Bearer {os.environ['OPENAI_API_KEY']}",
        "Content-Type": "application/json",
    },
)
data = json.loads(urllib.request.urlopen(req, timeout=300).read())
img = base64.b64decode(data["data"][0]["b64_json"])
with open(OUT_PATH, "wb") as f:
    f.write(img)
```

---

## Phase 5 : vérification et sidecars

Vérification côté Claude, indépendante de ce que Codex affirme :

```bash
ls -la "${TARGET_DIR}/${FINAL}.png" \
  && [ -s "${TARGET_DIR}/${FINAL}.png" ] \
  && file "${TARGET_DIR}/${FINAL}.png"
```

Le fichier doit exister, peser plus de 0 octet, et être identifié comme `PNG image data`. Si l'une des trois conditions échoue, la génération est considérée comme échouée, quoi qu'ait répondu Codex.

Puis écrire les sidecars :

`prompt.txt` : le contenu exact de `IMAGE_PROMPT`, rien d'autre.

`metadata.json` :

```json
{
  "slug": "lion-mafieux-savane-cigare",
  "file": "lion-mafieux-savane-cigare.png",
  "engine": "image_gen",
  "model": "image_gen natif Codex (session ChatGPT) — ou gpt-image-2 en variante clé API",
  "reference_photo": "<chemin de REF_PHOTO si édition guidée, sinon null>",
  "size": "1024x1024",
  "format": "png",
  "n": 1,
  "prompt_source": "intégré (méthode phase 2)",
  "prompt": "<IMAGE_PROMPT intégral>",
  "user_request": "<demande initiale de l'utilisateur, verbatim>",
  "created_at": "2026-07-11T14:30:52+02:00",
  "codex_version": "<sortie de codex --version>",
  "codex_command": "<commande exécutée, clé API exclue>",
  "version": 1
}
```

Si `metadata.json` existe déjà (régénération dans le même dossier), transformer le fichier en tableau JSON d'entrées, ou ajouter l'entrée au tableau existant. Ne jamais écraser l'historique.

---

## Phase 5 bis : post-traitement et dépôt web

Cette phase ne s'exécute QUE si le mode web est actif. Elle intervient après la vérification du master PNG, jamais avant.

### Principe de séparation

| Rôle | Emplacement | Contenu |
|---|---|---|
| Archive canonique | `$IMAGE_ROOT/<slug>/` | Master PNG pleine résolution, `prompt.txt`, `metadata.json` |
| Copie de travail | `<projet>/public/images/<slug>/` | Dérivés optimisés uniquement, servis au navigateur |

Le master PNG ne part jamais dans le dépôt Git : il est lourd, inutile en production, et pollue l'historique. Seuls les dérivés compressés sont déposés dans le projet. L'archive reste la source de vérité pour toute régénération ou tout nouveau dérivé.

### Recadrages et dérivés

L'ordre est toujours : recadrage d'abord, redimensionnement ensuite, compression en dernier.

```bash
MASTER="$IMAGE_ROOT/${SLUG}/${FINAL}.png"
WEB_DIR="${PROJECT_ROOT}/${WEB_ASSETS_DIR}/${SLUG}"
mkdir -p "${WEB_DIR}"

# Dérivés responsives WebP
for w in 480 768 1280 1920; do
  magick "${MASTER}" -resize "${w}x" -quality 82 "${WEB_DIR}/${FINAL}-${w}.webp"
done

# Dérivés AVIF (meilleure compression, support navigateur large depuis 2024)
for w in 480 768 1280 1920; do
  avifenc --min 0 --max 40 -a end-usage=q -a cq-level=28 \
    "${WEB_DIR}/${FINAL}-${w}.webp" "${WEB_DIR}/${FINAL}-${w}.avif" 2>/dev/null
done

# Fallback PNG unique, largeur intermédiaire
magick "${MASTER}" -resize "1280x" -strip "${WEB_DIR}/${FINAL}-1280.png"
```

Si `magick` est absent, replier sur `sips` (natif macOS) :

```bash
for w in 480 768 1280 1920; do
  cp "${MASTER}" "/tmp/${FINAL}-${w}.png"
  sips --resampleWidth "${w}" "/tmp/${FINAL}-${w}.png" >/dev/null
  cwebp -q 82 "/tmp/${FINAL}-${w}.png" -o "${WEB_DIR}/${FINAL}-${w}.webp"
done
```

Recadrages spécifiques par type :

| Type | Opération |
|---|---|
| `og` | Recadrage centré au ratio 1200x630 depuis le master 1536x1024, puis redimensionnement exact : `magick "$MASTER" -gravity center -crop 1536x806+0+0 +repage -resize 1200x630! -quality 88 "$WEB_DIR/og-image.jpg"` |
| `favicon` | Dérivation en cascade : 512, 192, 180, 32, 16. Vérifier la lisibilité à 32 pixels avant de valider. Générer `favicon.ico` si demandé : `magick "$MASTER" -define icon:auto-resize=64,48,32,16 "$WEB_DIR/favicon.ico"` |
| `avatar` | Recadrage carré centré, puis 128 et 64 |
| `icon` | Conserver l'alpha, ne jamais aplatir sur fond blanc |

### Contrôle du budget de poids

```bash
for f in "${WEB_DIR}"/*; do
  kb=$(( $(stat -f%z "$f") / 1024 ))
  echo "${kb} Ko : $(basename "$f")"
done
```

Si un dérivé dépasse le budget défini dans `WEB_WEIGHT_BUDGET_KB` pour son type, recompresser une fois avec une qualité abaissée de 10 points. Si le budget est encore dépassé après cette seconde passe, livrer quand même et signaler le dépassement dans le rapport, avec le poids réel. Ne jamais boucler indéfiniment sur la compression.

### Snippet HTML

Si `WEB_EMIT_SNIPPET: true`, produire un bloc prêt à coller, adapté au framework détecté en phase 0.

HTML natif :

```html
<picture>
  <source
    type="image/avif"
    srcset="/images/hero-cabinet-avocat-toulouse/hero-cabinet-avocat-toulouse-480.avif 480w,
            /images/hero-cabinet-avocat-toulouse/hero-cabinet-avocat-toulouse-768.avif 768w,
            /images/hero-cabinet-avocat-toulouse/hero-cabinet-avocat-toulouse-1280.avif 1280w,
            /images/hero-cabinet-avocat-toulouse/hero-cabinet-avocat-toulouse-1920.avif 1920w"
    sizes="100vw">
  <source
    type="image/webp"
    srcset="/images/hero-cabinet-avocat-toulouse/hero-cabinet-avocat-toulouse-480.webp 480w,
            /images/hero-cabinet-avocat-toulouse/hero-cabinet-avocat-toulouse-768.webp 768w,
            /images/hero-cabinet-avocat-toulouse/hero-cabinet-avocat-toulouse-1280.webp 1280w,
            /images/hero-cabinet-avocat-toulouse/hero-cabinet-avocat-toulouse-1920.webp 1920w"
    sizes="100vw">
  <img
    src="/images/hero-cabinet-avocat-toulouse/hero-cabinet-avocat-toulouse-1280.png"
    alt="Avocate en costume sombre accueillant un client dans un cabinet lumineux toulousain"
    width="1536" height="1024"
    loading="eager" fetchpriority="high" decoding="async">
</picture>
```

Règles de performance non négociables :
- `width` et `height` toujours renseignés, avec les dimensions du master : sans eux, le CLS explose.
- `loading="eager"` et `fetchpriority="high"` pour le hero uniquement. `loading="lazy"` pour tout le reste.
- `sizes` cohérent avec la largeur réelle du conteneur, pas `100vw` par défaut sur une carte de grille.

Si le projet utilise Next.js, livrer un composant `<Image>` avec `width`, `height`, `alt` et `priority` au lieu du `<picture>`. Si c'est Astro, livrer `<Image>` depuis `astro:assets`. Ne jamais livrer un `<picture>` manuel dans un framework qui gère déjà l'optimisation : cela double le travail et casse le pipeline de build.

Pour un `og`, livrer aussi les balises :

```html
<meta property="og:image" content="https://exemple.fr/images/og-cabinet-avocat-toulouse/og-image.jpg">
<meta property="og:image:width" content="1200">
<meta property="og:image:height" content="630">
<meta property="og:image:alt" content="...">
```

### Sidecars enrichis en mode web

Ajouter à `metadata.json` :

```json
{
  "web_asset_type": "hero",
  "web_project_root": "~/dev/cabinet-avocat",
  "web_assets_dir": "public/images/hero-cabinet-avocat-toulouse",
  "web_derivatives": ["480.webp", "768.webp", "1280.webp", "1920.webp", "480.avif", "768.avif", "1280.avif", "1920.avif", "1280.png"],
  "web_weights_kb": {"1920.avif": 138, "1920.webp": 191},
  "alt": "Avocate en costume sombre accueillant un client dans un cabinet lumineux toulousain",
  "style_guide_applied": true,
  "page": "accueil"
}
```

---

## Phase 5 ter : déclinaisons multi-formats

Cette phase s'exécute dès qu'une ou plusieurs typologies du catalogue sont demandées, en mode web ou non. Elle transforme UN master en N exports.

### Algorithme

Pour chaque typologie demandée :

1. Lire le ratio cible et la cible en pixels dans le catalogue.
2. Calculer le rectangle de recadrage maximal du master qui respecte le ratio cible, centré, ou décalé selon la zone sûre de la typologie.
3. Recadrer, puis redimensionner vers la cible exacte.
4. Contrôler le facteur d'agrandissement contre `UPSCALE_MAX_FACTOR`. Au-delà de 2,0x, STOP sur cet export et signaler.
5. Encoder au format de livraison de la typologie, à la qualité configurée.
6. Vérifier le poids contre `EXPORT_MAX_KB`. Si dépassement, une seule passe de recompression, puis livrer en signalant.
7. Contrôler la zone sûre : le sujet principal est-il toujours dans le cadre ? Sur les ratios extrêmes (4:1, 6:1, 9:16), inspecter visuellement l'export avant de le valider. Un recadrage qui décapite le sujet est un échec, pas un export.

```bash
MASTER="$IMAGE_ROOT/${SLUG}/${FINAL}.png"
EXPORTS="$IMAGE_ROOT/${SLUG}/exports"
mkdir -p "${EXPORTS}"

# Recadrage au ratio cible puis redimensionnement exact
# Exemple : bannière LinkedIn 1584x396, ratio 4:1
magick "${MASTER}" \
  -gravity center \
  -crop 4:1 +repage \
  -resize 1584x396^ \
  -gravity center -extent 1584x396 \
  -quality 88 -strip \
  "${EXPORTS}/li-banner-profil-1584x396.jpg"

# Exemple : story 9:16, avec recadrage centré
magick "${MASTER}" \
  -gravity center -crop 9:16 +repage \
  -resize 1080x1920^ -gravity center -extent 1080x1920 \
  -quality 88 -strip \
  "${EXPORTS}/ig-story-1080x1920.jpg"

# Exemple : avatar circulaire, recadrage carré centré avec marge
magick "${MASTER}" \
  -gravity center -crop 1:1 +repage \
  -resize 800x800 -quality 90 -strip \
  "${EXPORTS}/avatar-li-800x800.jpg"

# Contrôle systématique
for f in "${EXPORTS}"/*; do
  echo "$(identify -format '%wx%h' "$f") | $(( $(stat -f%z "$f") / 1024 )) Ko | $(basename "$f")"
done
```

Si `magick` est absent, replier sur `sips` pour le redimensionnement et `cwebp` pour l'encodage WebP. `sips` ne sait pas recadrer à un ratio arbitraire de manière élégante : dans ce cas, utiliser Pillow via un script Python temporaire dans `/tmp`.

### Cas particuliers de recadrage

| Typologie | Décalage du recadrage |
|---|---|
| `li-banner-profil` | Recadrage centré, puis vérifier que le sujet n'est pas dans le quart inférieur gauche, masqué par l'avatar. Si oui, décaler le recadrage vers la droite. |
| `yt-thumb` | Éviter le coin inférieur droit, occupé par le badge de durée. |
| `yt-banner` | Le sujet doit tenir dans le rectangle central 1546x423, sinon il disparaît sur mobile et TV. |
| `ig-reel-cover` | Le sujet doit tenir dans le carré central 1080x1080 : c'est ce que voit la grille de profil. |
| `tt-cover` | La colonne d'icônes occupe 200 pixels à droite. |
| `avatar-*` | Cercle inscrit : tout ce qui dépasse du cercle sera coupé. |
| `og` | Recadrage centré 1200x630 depuis le master paysage. |

### Génération de plusieurs masters

Si les typologies demandées imposent des ratios incompatibles (par exemple `li-banner-profil` en 4:1 et `ig-story` en 9:16 : un rapport de 1 à 7 entre les deux), ne pas forcer un recadrage commun. Générer un master par famille de ratio :

| Famille de ratio | Typologies couvertes par un seul master |
|---|---|
| Panoramique (3:1 à 6:1) | `li-banner-profil`, `li-banner-page`, `x-banner`, `twitch-banner`, `mail-header` |
| Paysage (16:9, 1.91:1) | `yt-thumb`, `og`, `fb-post`, `x-post`, `ads-google-paysage`, `hero`, `doc-slide` |
| Carré (1:1) | `ig-post-carre`, `li-post-carre`, `avatar-*`, `logo`, `icon`, `ecom-packshot` |
| Portrait (4:5, 2:3) | `li-post-portrait`, `ig-post-portrait`, `pin-standard`, `ads-google-portrait` |
| Vertical (9:16) | `ig-story`, `ig-reel-cover`, `fb-story`, `tt-cover`, `yt-short-cover`, `ads-meta-story` |

Un master par famille utilisée. Chaque master reçoit son propre slug et son propre dossier. Annoncer le nombre de générations avant de lancer, car chacune consomme du quota de l'abonnement, ou du budget API en variante B.

---

## Phase 6 : rapport final

Sortie utilisateur, exactement dans ce format, sans préambule ni fioriture :

```
Chemin : $IMAGE_ROOT/lion-mafieux-savane-cigare/lion-mafieux-savane-cigare.png
Moteur : image_gen (natif Codex)
Taille : 1024x1024
```

Ajouter une ligne `Note :` uniquement si une décision non triviale a été prise (ratio ajusté, variante versionnée créée, flag Codex adapté). Sinon, s'arrêter aux trois lignes.

### Rapport en mode web

```
Master : $IMAGE_ROOT/hero-cabinet-avocat-toulouse/hero-cabinet-avocat-toulouse.png
Moteur : image_gen (natif Codex)
Type : hero
Dérivés : public/images/hero-cabinet-avocat-toulouse/ (9 fichiers, AVIF 1920 = 138 Ko)
Alt : Avocate en costume sombre accueillant un client dans un cabinet lumineux toulousain
```

Puis le snippet HTML dans un bloc de code, sans commentaire superflu autour. Ajouter une ligne `Note :` uniquement en cas de dépassement de budget, d'outil de conversion manquant, ou d'exception au `style-guide.txt`.

### Rapport en mode déclinaison multi-formats

```
Master : $IMAGE_ROOT/avocate-toulouse-cabinet-lumineux/avocate-toulouse-cabinet-lumineux.png
Moteur : image_gen (natif Codex)
Génération : 1536x1024 (ratio natif le plus proche des cibles paysage)

Exports (5) dans exports/ :
  li-banner-profil-1584x396.jpg    182 Ko   sujet décalé à droite, avatar desktop respecté
  li-post-paysage-1200x627.jpg     146 Ko
  yt-thumb-1280x720.jpg            168 Ko   coin inférieur droit dégagé
  og-1200x630.jpg                  141 Ko
  fb-post-1200x630.jpg             141 Ko
```

Ajouter une ligne `Note :` par décision non triviale : upscale supérieur à 1,3x, export abandonné pour cause de recadrage destructeur, master supplémentaire généré pour un ratio incompatible, budget dépassé.

---

## Contraintes

À faire :
- Toujours passer par Codex CLI pour la génération.
- Toujours utiliser le moteur résolu en phase 0.6 : `image_gen` natif de Codex par défaut, `gpt-image-2` par clé API uniquement si l'utilisateur l'a choisi.
- Toujours construire un prompt image complet et en anglais (méthode phase 2), couvrant sujet, composition, éclairage, palette et style.
- Toujours vérifier le fichier sur disque après génération, indépendamment de ce que Codex rapporte.
- Toujours archiver `prompt.txt` et `metadata.json` à côté de l'image.

À ne JAMAIS faire :
- Utiliser un outil de génération d'image CÔTÉ CLAUDE (MCP image, outil intégré à Claude) : la génération se fait dans Codex, jamais dans Claude.
- En variante clé API, retomber sur un autre modèle si `gpt-image-2` échoue.
- Demander la clé API dans le chat, l'afficher, la logger, ou l'écrire dans un fichier.
- Écraser un fichier existant.
- Écrire l'image ailleurs que dans `$IMAGE_ROOT/<slug>/`.
- Inventer un nom de fichier générique (`image.png`, `output-1.png`, `generated.png`).
- Livrer un prompt vague, en français, ou réduit à une simple liste de mots-clés.
- Utiliser un tiret cadratin dans les sorties texte.
- Annoncer un succès sans avoir vérifié le fichier sur disque.

### Spécifique au mode web

À faire :
- Générer et appliquer un `style-guide.txt` par projet, pour que les images d'un même site forment une série cohérente.
- Lire la palette réelle du projet (`tailwind.config`, variables CSS, tokens) avant de décrire une couleur.
- Livrer WebP et AVIF avec un fallback, jamais un PNG seul en production.
- Renseigner `width`, `height` et `alt` sur chaque balise image livrée.
- Respecter le budget de poids par type d'asset.
- Garder le sujet dans les 80 pour cent centraux, à cause des recadrages responsives et og.

À ne JAMAIS faire :
- Graver du texte, un titre, un logo, un prix ou un slogan dans le pixel d'une image de site. Le texte se fait en HTML.
- Copier le master PNG pleine résolution dans le dépôt du projet.
- Livrer une image sans `alt`, ou avec un `alt` bourré de mots-clés.
- Livrer une image sans `width` et `height` : c'est du CLS garanti.
- Générer un `<picture>` manuel dans un projet Next.js ou Astro qui gère déjà l'optimisation d'images.
- Écraser un asset déjà référencé dans le code du site sans le signaler : vérifier d'abord avec `grep -r "<slug>" --include="*.{html,jsx,tsx,vue,astro,css,scss}"`.
- Inventer une palette de marque quand elle est lisible dans le code du projet.
- Générer un visage reconnaissable de personne réelle, ou une marque déposée visible.

### Spécifique aux typologies et déclinaisons

À faire :
- Résoudre la taille de génération à partir du cache de capacités, jamais à partir de dimensions supposées.
- Écrire le prompt en connaissance du recadrage final, en injectant la contrainte de composition du ratio cible.
- Respecter la zone sûre de chaque plateforme : avatar circulaire, bandes d'interface des stories, rectangle central des bannières YouTube, badge de durée des miniatures.
- Générer un master par famille de ratio quand les cibles sont incompatibles, et annoncer le nombre de générations avant de lancer.
- Inspecter visuellement chaque export en ratio extrême avant de le valider.

À ne JAMAIS faire :
- Fabriquer une bannière 4:1 par recadrage brutal d'une image composée pour du 3:2 : le sujet sera décapité.
- Étirer une image pour atteindre un ratio. Recadrer, jamais déformer.
- Livrer un export au-delà de 2,0x d'agrandissement sans avertir de la perte de qualité.
- Promettre du 300 dpi print alors que la résolution native du modèle plafonne bien en dessous.
- Graver du texte dans une image d'annonce, de site, d'email ou de fiche produit.
- Livrer un avatar dont le sujet touche les bords : l'affichage circulaire l'amputera.
- Empiler dix exports depuis un master dont le cadrage n'en supporte que trois.

---

## Gestion des erreurs

| Situation | Comportement |
|---|---|
| `codex` introuvable | STOP. Demander l'installation. Ne rien générer. |
| `OPENAI_API_KEY` absente alors que `image_path = images_api` | STOP. Demander une configuration locale dans le shell profile. Ne jamais accepter la clé en clair dans la conversation. |
| Aucune session Codex active (`codex login` jamais fait) | STOP. Demander à l'utilisateur de lancer `codex login` dans son terminal. |
| Session d'abonnement expirée ou invalide | STOP. Demander de relancer `codex login`. Ne JAMAIS proposer une clé API comme contournement automatique : c'est une décision de facturation qui appartient à l'utilisateur seul. |
| Quota d'abonnement épuisé (fenêtre horaire ou hebdomadaire Codex) | STOP. Remonter le message brut, avec l'heure de réinitialisation si Codex la donne. Ne pas retenter en boucle. Ne pas basculer sur une clé API sans accord explicite. |
| Codex réclame une clé API alors que `AUTH_MODE=chatgpt` | Le chemin de génération est mauvais, pas l'authentification. Ne pas fournir de clé. Relancer le sondage de la phase 0.6 et appliquer sa conclusion. |
| `image_path = unavailable` | STOP. Ni l'outil `image_gen` natif ni une clé API ne permettent de générer. Exposer les options sans en choisir une (relancer/réparer la session Codex, ou configurer une clé API), attendre la décision. Ne jamais utiliser un outil d'image côté Claude pour compenser. |
| Codex refuse de démarrer : `Not inside a trusted directory` | Ajouter `--skip-git-repo-check`. `IMAGE_ROOT` et `/tmp` ne sont pas des repos git. |
| Codex affiche `No prompt provided` ou ignore le prompt | Le prompt a été avalé par `-i` (flag variadic). Passer le prompt via `stdin` (`printf '%s' "$INSTRUCTION" | codex exec ...`), jamais en argument positionnel quand `-i` est présent. |
| `image_gen` a écrit dans `~/.codex/generated_images/…` mais rien dans le dossier cible | Normal : l'instruction doit faire copier le fichier vers `<FINAL_NAME>.png` avec `cp -n`. Contrôler la copie côté Claude en phase 5, c'est la vérification qui fait foi. |
| `REF_PHOTO` introuvable ou n'est pas une image | STOP avant l'appel. Demander le bon chemin. Ne pas générer sans référence si l'utilisateur en attendait une, sinon le visage sera inventé. |
| API renvoie `model_not_found` sur `gpt-image-2` | STOP. Remonter l'erreur brute. Aucun repli sur un autre modèle. Proposer à l'utilisateur de vérifier l'accès au modèle sur son compte. |
| API renvoie une erreur de quota ou de facturation | STOP. Remonter l'erreur brute. Ne pas retenter en boucle. |
| Refus du filtre de contenu | STOP. Remonter le motif. Proposer une reformulation du prompt, ne pas la générer d'office. |
| Timeout Codex | Relancer UNE fois. Second échec : STOP et rapport d'erreur. |
| Réseau bloqué par le sandbox | Vérifier que `sandbox_workspace_write.network_access=true` est bien passé. Si le flag `-c` n'existe pas dans la version installée, signaler et demander la marche à suivre. |
| Fichier absent après un `STATUS=OK` de Codex | Traiter comme un échec. Ne pas faire confiance au rapport de Codex sur la seule foi de son texte. |
| Demande d'image ambiguë | UNE question de clarification maximum, puis avancer avec des choix explicites annoncés. |
| Ratio demandé non supporté | Prendre la taille supportée la plus proche, le signaler dans le rapport. |
| Aucun outil de conversion disponible en mode web | Ne pas bloquer. Livrer le master PNG, sauter les dérivés, signaler et proposer `brew install webp imagemagick`. |
| Aucun dossier d'assets détecté en mode web | UNE question : `public/images/` par défaut, ou autre chemin. |
| `style-guide.txt` absent sur un projet existant qui a déjà des images | Le reconstruire à partir des images existantes et de la charte du code, puis le soumettre à validation en une phrase avant de générer. |
| Style demandé contredisant le `style-guide.txt` | Signaler en une phrase. Demander : exception ponctuelle, ou mise à jour du guide. Ne pas trancher seul. |
| Budget de poids dépassé après recompression | Livrer, signaler le poids réel, ne pas boucler. |
| Slug déjà référencé dans le code du site | STOP avant écrasement. Lister les fichiers qui le référencent et demander : nouvelle version, ou remplacement assumé. |
| Demande de texte gravé dans une image de site | Rappeler le coût SEO et accessibilité en une phrase, proposer le texte en HTML par-dessus l'image. Ne graver que sur insistance explicite avec libellé exact. |
| Cache de capacités absent ou périmé | Lancer le sondage des tailles natives via Codex, écrire le cache, puis continuer. Ne jamais supposer les tailles. |
| Ratio cible impossible à atteindre sans amputer le sujet | STOP sur cet export. Proposer une génération dédiée avec une composition adaptée au ratio. Ne jamais livrer un recadrage destructeur. |
| Agrandissement supérieur à 2,0x nécessaire | STOP avant livraison. Signaler, proposer un upscaler dédié ou une cible revue à la baisse. |
| Cible print à 300 dpi | Expliquer la limite de résolution native en une phrase, proposer l'upscale externe, ne jamais présenter un agrandissement Lanczos comme du print prêt à imprimer. |
| Typologies aux ratios incompatibles dans une même demande | Annoncer le nombre de masters nécessaires et le coût API, attendre l'accord, puis générer. |
| Export dépassant `EXPORT_MAX_KB` | Une passe de recompression, puis livrer en signalant le poids réel. |
| Texte demandé dans une miniature YouTube | Accepter avec libellé exact de 3 à 5 mots, avertir de la qualité de rendu du texte par le modèle, inspecter visuellement avant livraison. |

---

## Exemples

### Exemple 1 : demande simple

**Utilisateur** : « Génère-moi un lion mafieux dans la savane avec un cigare. »

**Déroulé** :
- Phase 0 : Codex présent, `AUTH_MODE=chatgpt` (session ChatGPT active), `image_path=image_gen` lu dans le cache, dossier racine inscriptible. Aucune clé API n'entre en jeu.
- Phase 1 : sujet = lion anthropomorphe en costume, cigare, savane. Usage non précisé, pas de signal de format, donc `1024x1024`. Slug = `lion-mafieux-savane-cigare`.
- Phase 2 : le prompt image est construit en anglais (méthode intégrée).
- Phase 3 : création de `$IMAGE_ROOT/lion-mafieux-savane-cigare/`. Aucune collision.
- Phase 4 : `printf '%s' "$INSTRUCTION" | codex exec --cd ... --skip-git-repo-check --sandbox workspace-write -c sandbox_workspace_write.network_access=true` (moteur `image_gen`).
- Phase 5 : fichier vérifié, PNG, 1,4 Mo. Sidecars écrits.

**Sortie** :

```
Chemin : $IMAGE_ROOT/lion-mafieux-savane-cigare/lion-mafieux-savane-cigare.png
Outil  : image_gen (natif Codex)
Taille : 1024x1024
```

### Exemple 2 : régénération et format dérivé du contexte

**Utilisateur** : « Refais-moi la même mais en bannière LinkedIn. »

**Déroulé** :
- Signal « bannière LinkedIn » donc `1536x1024`.
- Slug identique : `lion-mafieux-savane-cigare`. Le dossier existe, `lion-mafieux-savane-cigare.png` existe. Anticollision : le fichier devient `lion-mafieux-savane-cigare-v2.png`.
- `metadata.json` reçoit une seconde entrée, la première est conservée.

**Sortie** :

```
Chemin : $IMAGE_ROOT/lion-mafieux-savane-cigare/lion-mafieux-savane-cigare-v2.png
Moteur : image_gen (natif Codex)
Taille : 1536x1024
Note : variante v2 créée, le fichier d'origine est conservé.
```

### Exemple 3 : session d'abonnement expirée

**Utilisateur** : « Fais-moi une illustration pour mon article sur le RGPD. »

**Déroulé** : phase 0.2 constate `AUTH_MODE=chatgpt`, mais `codex login status` remonte une session expirée. Arrêt immédiat, aucune génération, aucun dossier créé. Aucune clé API n'est proposée en contournement.

**Sortie** :

```
STOP : la session Codex liée à ton abonnement a expiré.

Relance dans ton terminal :
  codex login

Puis relance la demande. Je ne bascule pas sur une clé API de mon côté : ce serait un changement de facturation, c'est ta décision.
```

### Exemple 4 : hero de landing page (mode web)

**Utilisateur** : « Il me faut le hero de la page d'accueil du site du cabinet d'avocats. »

**Déroulé** :
- Phase 0 : `astro.config.mjs` présent, `public/images/` détecté, `magick` et `cwebp` disponibles. Mode web activé.
- Phase 1 : type = `hero`, taille de génération `1536x1024`. Slug = `hero-cabinet-avocat-toulouse`.
- Direction artistique : `.codex-image/style-guide.txt` absent. Lecture de `tailwind.config.mjs`, palette réelle récupérée (bleu nuit `#0B1F3A`, or `#C9A227`). Guide créé, une phrase de validation demandée.
- Phase 2 : prompt enrichi (méthode intégrée), avec zone calme sur le tiers droit pour le titre et le CTA, aucun texte gravé. Alt produit.
- Phase 4 : génération via Codex, master PNG vérifié.
- Phase 5 bis : 4 largeurs en WebP et AVIF, fallback PNG 1280, AVIF 1920 à 138 Ko, sous le budget de 200 Ko. Framework Astro détecté, donc snippet `astro:assets` et non `<picture>` manuel.

**Sortie** :

```
Master : $IMAGE_ROOT/hero-cabinet-avocat-toulouse/hero-cabinet-avocat-toulouse.png
Moteur : image_gen (natif Codex)
Type : hero
Dérivés : public/images/hero-cabinet-avocat-toulouse/ (9 fichiers, AVIF 1920 = 138 Ko)
Alt : Avocate en costume sombre accueillant un client dans un cabinet lumineux toulousain
```

```astro
---
import { Image } from 'astro:assets';
import hero from '../assets/hero-cabinet-avocat-toulouse.png';
---
<Image src={hero} alt="Avocate en costume sombre accueillant un client dans un cabinet lumineux toulousain"
       widths={[480, 768, 1280, 1920]} sizes="100vw" format="avif" loading="eager" />
```

```
Note : style-guide.txt créé à partir de la palette Tailwind du projet. À valider avant la prochaine image du site.
```

### Exemple 5 : lot d'assets pour une page

**Utilisateur** : « Génère les visuels de la page Services : le hero et les 3 illustrations de section. »

**Déroulé** :
- Le `style-guide.txt` existe déjà, il est lu et préfixé aux 4 prompts. Aucune nouvelle direction artistique n'est inventée.
- 4 slugs : `hero-services-cabinet-avocat`, `section-droit-social`, `section-droit-commercial`, `section-contentieux`.
- Génération séquentielle, un dossier d'archive par slug, un dossier de dérivés par slug.
- Les 3 sections partagent le même cadrage et le même traitement lumineux, ce qui rend la page visuellement cohérente.
- Un seul rapport groupé en sortie, avec un tableau des 4 assets, leurs poids et leurs alt, puis les 4 snippets.

### Exemple 6 : kit réseaux sociaux complet

**Utilisateur** : « Il me faut le kit visuel LinkedIn et Instagram de mon cabinet : bannière, avatar, un post et une story. »

**Déroulé** :
- Phase 0.6 : cache de capacités lu, tailles natives `1024x1024`, `1024x1536`, `1536x1024`.
- Phase 1 : quatre typologies demandées, `li-banner-profil` (4:1), `avatar-li` (1:1), `li-post-portrait` (4:5), `ig-story` (9:16).
- Analyse des familles de ratio : panoramique, carré, portrait, vertical. Quatre familles, donc quatre masters. Une bannière 4:1 et une story 9:16 ne peuvent pas venir du même cadrage, le rapport de forme va de 4 à 0,56.
- Annonce à l'utilisateur : « 4 générations nécessaires, les ratios sont incompatibles entre eux. Je lance ? »
- `style-guide.txt` créé une fois, appliqué aux 4 prompts pour que le kit forme une série.
- 4 masters, 4 dossiers, exports dérivés dans chacun. La bannière est recadrée avec le sujet décalé à droite pour ne pas être masqué par l'avatar en desktop. La story réserve les bandes d'interface haut et bas.

**Sortie** : un rapport groupé listant les 4 masters, les exports, les poids, et une note sur le décalage de la bannière.

### Exemple 7 : déclinaison depuis un master unique

**Utilisateur** : « Reprends l'image du cabinet et sors-moi tous les formats paysage : og, miniature YouTube, post Facebook. »

**Déroulé** :
- Aucune nouvelle génération. Les trois cibles sont dans la même famille de ratio (paysage), le master `1536x1024` existant les couvre toutes.
- Phase 5 ter uniquement : trois recadrages, trois encodages, contrôle des poids, contrôle du coin inférieur droit pour la miniature YouTube.
- Coût API : zéro.

**Sortie** : les trois exports listés, avec la mention explicite qu'aucune génération n'a été relancée.

### Exemple 8 : portrait à partir d'une photo de référence (édition guidée)

**Utilisateur** : « Génère une image de moi qui tiens un léopard en laisse », en fournissant le chemin de sa photo studio.

**Déroulé** :
- Phase 0 : `image_path=image_gen` (aucune clé API), racine inscriptible. La photo de référence existe et est un PNG valide, `REF_PHOTO` renseigné.
- Phase 1 : sujet = l'homme de la photo tenant un léopard en laisse. Pas de signal de format fort ; composition verticale naturelle (homme debout + fauve assis) donc `1024x1536`. Slug = `alex-leopard-en-laisse` (le préfixe `alex` vient de `SLUG_IDENTITY` renseigné à l'installation ; sans identité configurée, le slug décrit seulement le sujet).
- Phase 2 : prompt (méthode intégrée) avec consigne de préserver l'identité de la référence ; le prompt final rappelle « the exact same man shown in the provided reference photograph ».
- Phase 4 : variante A, `printf '%s' "$INSTRUCTION" | codex exec --cd ... --skip-git-repo-check --sandbox workspace-write -c ... -i "$REF_PHOTO"`. `image_gen` écrit dans `~/.codex/generated_images/…` puis copie vers `alex-leopard-en-laisse.png`.
- Phase 5 : fichier vérifié (PNG 1024x1536), inspection visuelle du visage contre la référence, sidecars écrits (`reference_photo` renseigné).

**Sortie** :

```
Chemin : $IMAGE_ROOT/alex-leopard-en-laisse/alex-leopard-en-laisse.png
Outil  : image_gen (natif Codex) — édition guidée par photo de référence
Taille : 1024x1536
```

---

## Vérification avant livraison

Avant de rendre le rapport final, contrôler :

1. La génération est bien passée par Codex CLI, pas par un outil côté Claude.
2. Le moteur correspond à celui résolu en phase 0.6 : `image_gen` natif (défaut) ou `gpt-image-2` par clé API si l'utilisateur l'a choisi ; l'instruction Codex est celle de la bonne variante, et toute photo de référence a été passée via `-i` avec un prompt qui ordonne de préserver l'identité.
3. Le prompt image est complet et rédigé en anglais (méthode phase 2, ou skill de prompt si branché).
4. Le fichier existe sur disque, pèse plus de 0 octet, et `file` le reconnaît comme PNG.
5. Le chemin est bien `$IMAGE_ROOT/<slug>/<nom>.png`.
6. Aucun fichier existant n'a été écrasé.
7. `prompt.txt` et `metadata.json` sont présents et à jour.
8. La clé API n'apparaît nulle part : ni dans le chat, ni dans les fichiers, ni dans les logs.
9. Le rapport final ne contient aucun tiret cadratin.

### Contrôles supplémentaires en mode web

10. Le `style-guide.txt` du projet a été lu, ou créé puis soumis à validation.
11. Aucun texte n'est gravé dans l'image, sauf demande explicite avec libellé exact.
12. Les dérivés WebP et AVIF existent, et chacun est sous son budget de poids, ou le dépassement est signalé.
13. Le master PNG est resté dans l'archive et n'a PAS été copié dans le dépôt du projet.
14. Le snippet livré correspond au framework réellement détecté, pas à un `<picture>` générique.
15. `alt`, `width` et `height` sont renseignés sur chaque image livrée.
16. Aucun asset déjà référencé dans le code n'a été écrasé sans validation.

### Contrôles supplémentaires en mode typologies et déclinaisons

17. La taille de génération vient du cache de capacités, pas d'une supposition.
18. Le prompt a été composé pour le ratio final, pas recadré après coup dans l'espoir que ça passe.
19. Chaque export respecte les dimensions exactes de sa typologie dans le catalogue.
20. Chaque export respecte la zone sûre de sa plateforme, et les ratios extrêmes ont été inspectés visuellement.
21. Aucun export ne dépasse 2,0x d'agrandissement sans avertissement.
22. Aucune image n'a été déformée pour atteindre un ratio.
23. Le nombre de masters générés a été annoncé et validé avant de consommer le quota.
24. Le mode d'authentification a été constaté en phase 0, et l'instruction Codex envoyée est celle du bon mode.
25. Aucune bascule de l'abonnement vers une clé API n'a été faite sans décision explicite de l'utilisateur.

Si un seul contrôle échoue, corriger avant de répondre.
