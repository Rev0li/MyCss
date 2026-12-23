# MyCss

Design system de l'univers Rev0 : tokens (palette, typographie, formes, mouvement) et composants, en CSS pur (aucun framework). Les composants sont réglés sur les vraies pages du portfolio, puis extraits ici.

## Utilisation

```css
@import url('https://cdn.jsdelivr.net/gh/Rev0li/MyCss@v1.9.0/dist/rv-tokens.css');
@import url('https://cdn.jsdelivr.net/gh/Rev0li/MyCss@v1.9.0/dist/rv-components.css');
/* Optionnel : base de page (body, liens, focus), si la page n'a pas déjà la sienne */
@import url('https://cdn.jsdelivr.net/gh/Rev0li/MyCss@v1.9.0/dist/rv-base.css');
```

Toujours pointer sur un **tag** (`@v1.9.0`), jamais sur `@main`.

Polices (Google Fonts ou Fontsource) : Schibsted Grotesk, Pixelify Sans, JetBrains Mono — lien complet en tête de `dist/rv-tokens.css`.

**Vitrine :** `python3 -m http.server` à la racine du repo, puis ouvrir http://localhost:8000 (en `file://`, les icônes ne s'affichent pas). Elle montre tokens et composants, avec un sélecteur de thème (auto, clair, sombre) et de mode (Rev0, sobre). Elle sert aussi de test visuel.

## Fichiers

| Fichier | Contenu | Touche aux éléments ? |
|---|---|---|
| `dist/rv-tokens.css` | Custom properties `--rv-*` : couleurs, typo, formes, mouvement, modes | non (`:root` et attributs) |
| `dist/rv-components.css` | Classes `.rv-*` : composants | non |
| `dist/rv-base.css` | Base de page : `body`, liens, focus, défilement | oui, optionnel |
| `dist/rv-themes.css` | Variantes de style (`data-skin`), un bloc de valeurs chacune | non, optionnel |
| `assets/stickers/` | Stickers kawaii (SVG) | — |
| `assets/icons/ui/` | Pictos au trait : thème, cadenas, 7 domaines de la stack | — |
| `assets/icons/tools/` + `tools.json` | Icônes d'outils et de marques (Simple Icons, CC0), couleur de marque dans le JSON | — |
| `assets/favicon.svg` | Favicon Rev0 | — |
| `index.html` | Vitrine | — |

## Modes

| Mode | Activation | Pour |
|---|---|---|
| Clair | par défaut | home, pages projet |
| Sombre | `prefers-color-scheme`, ou `data-theme="dark"` | idem |
| Sobre | `data-mode="sobre"` ; sombre avec le thème de la page | cas d'étude, applis (rev0auth…) |

Les attributs marchent sur `<html>` ou sur un bloc :

```html
<html data-theme="dark">
<section data-mode="sobre">…</section>
```

Le mode sobre suit le thème : `data-theme="dark"` sur la page (ou `prefers-color-scheme: dark`) passe aussi les blocs sobres en sombre ; `data-theme="light"` sur un bloc le garde clair.

## Changer de style, ajouter une variante

- **Changer le style de tout l'univers** : modifier les valeurs dans `rv-tokens.css`.
- **Ajouter une variante** : copier un bloc dans `rv-themes.css`, changer son nom et ses valeurs, puis `<html data-skin="ambre">`. `light-dark(clair, sombre)` donne les deux thèmes sur une ligne.
- Ensuite : nouveau tag, puis nouveau numéro de version dans chaque projet.

Pour que ça marche partout, une application n'écrit que du **placement** : ses couleurs, formes et boutons viennent d'ici. Un composant qui manque s'ajoute dans MyCss.

## Composants (v1.5)

| Classe | Rôle | En sobre |
|---|---|---|
| `.rv-label` `.rv-mono` `.rv-px` `.rv-muted` `.rv-hair` `.rv-sr` | Typo utilitaire, filet, texte pour lecteur d'écran | `.rv-px` passe en police normale |
| `.rv-sec` `.rv-h2` | Section avec gouttières, grand titre | titre 44 px (token) |
| `.rv-win` + `-wrap` `-bar` `-title` `-ghost` `-tip`, `.rv-gels` `.rv-gel` | Fenêtre rétro ; barre déplaçable avec `data-drag` (JS de la page : `--x` / `--y`, `.rv-win-lifted`) | sans ombre dure ni trame, pastilles grises |
| `.rv-pill` `.solid` `.gel` `.danger` · `.sm` `.big` `.block` | Boutons et liens-boutons ; **un seul gel par écran** | gel → bouton plein turquoise |
| `.rv-ulink` | Lien souligné | — |
| `.rv-dot` | Pastille « en ligne » qui pulse | — |
| `.rv-next` `.rv-next-q` `.rv-bob` | Question de bas de section qui mène à la suivante | — |
| `.rv-nav` `.rv-nav-link` `.rv-nav-cta` `.rv-icon-btn` `.rv-avatar` | Barre du haut collante (56 px) | avatar à bord fin |
| `.rv-brand` `.rv-nav-end` | Dans la barre : nom du site, groupe d'outils à droite. Modèle complet de la **barre commune** des applications dans la vitrine | — |
| `.rv-seg` | Sélecteur à deux ou trois choix (`aria-current="page"`, `aria-pressed`, `aria-selected`) | bord fin, sans ombre |
| `.rv-menu` | Menu déroulant, dans un parent `position: relative` ; `.danger` pour une action risquée | bord fin, ombre douce |
| `.rv-footer` | Pied de page : `<footer class="rv-footer"><a href="…">GitHub</a>…</footer>` | — |
| `.rv-dialog` + `-body` `-head` | Fenêtre par-dessus la page : `<dialog class="rv-win rv-dialog">`, ouverte avec `showModal()` | comme `.rv-win` |
| `.rv-list` | Liste simple : texte à gauche, état ou bouton à droite | identique |
| `.rv-swatch` + `.none` | Pastille de couleur à choisir (`--c`, `aria-pressed`) ; `.none` = gomme | identique |
| `.rv-app` `.rv-app-tile` | Icône de bureau : tuile colorée (`--c`) et son titre, pour des liens vers d'autres sites. Icônes dans `assets/icons/liens` | droite, sans ombre |
| `.rv-field` | Champ de saisie, liste, zone de texte ; `aria-invalid="true"` = erreur | bord fin |
| `.rv-msg` `.ok` `.error` `.warning` | Résultat d'une action | — |
| `.rv-key` `.rv-hint` | Touche en relief (`aria-pressed` / `aria-selected` = enfoncée), consigne « touchez » | relief remplacé par un fond turquoise doux |
| `.rv-ico` | Icône de `assets/icons`, couleur du texte : `<i class="rv-ico" style="--ico: url('https://cdn.jsdelivr.net/gh/Rev0li/MyCss@v1.9.0/assets/icons/tools/docker.svg')"></i>`. **Adresse absolue obligatoire.** Taille : `--rv-ico-size` | — |
| `.rv-sticker` | Sticker penché qui se redresse au survol (`<img>` ou `<svg>`), `--r` = angle ; 3 max par site | masqué |

Petits écrans (≤ 760 px) : cibles de 44 px dans la barre, pas de déplacement des fenêtres au doigt. Les réglages de mise en page propres à une page (gouttières et tailles de titre en mobile, sections plein écran, stickers) restent dans la page.

## Règles

- 2 couleurs fortes max : `--rv-turq`, `--rv-rose`. `--rv-ocre` en détail. `--rv-violet` = IA uniquement.
- Texte coloré → variante `-ink` (≥ 4,5:1 sur `bg` et `surface`).
- Texte posé sur une couleur → `--rv-on-accent`.
- États : `--rv-success`, `--rv-danger`, `--rv-warning` (+ `-ink`, `-soft`), jamais décoratifs.
- Animations ≤ `--rv-dur-slow` (300 ms), coupées par `prefers-reduced-motion`.
- Traits : `--rv-line` (filets), `--rv-line-strong` (contours de tags, puces).
- Arrondis : `xs` 6 · `sm` 8 · `md` 10 · `window` 12 · `lg` 16 · `control` 999 (8 en sobre).
- Verre (étiquettes posées sur une image) : `--rv-glass`, `--rv-glass-strong`, `--rv-glass-line`.

## Versions

- **v1.9.0** — liste simple `.rv-list`.
- **v1.8.0** — fenêtre `.rv-dialog`, pastille de couleur `.rv-swatch`, séparateur `<hr>` dans `.rv-menu`.
- **v1.7.0** — icônes de bureau `.rv-app`, icônes de liens (GitHub, LinkedIn, Instagram, TikTok, Jellyfin).
- **v1.6.0** — pied de page `.rv-footer`.
- **v1.5.0** — boutons `.sm`, `.block`, `.danger`, message `.rv-msg`, page courante de `.rv-nav-link` (remontés de SongSurf et rev0auth).
- **v1.4.0** — barre commune des applications (`.rv-brand`, `.rv-nav-end`, `.rv-seg`, `.rv-menu`), `.rv-field`, variantes (`rv-themes.css`), bouton gel qui suit la couleur du thème.
- **v1.3.0** — stickers, icônes et favicon dans `assets/` (copiés du portfolio), composants `.rv-ico` et `.rv-sticker`.
- **v1.2.0** — composants (`rv-components.css`), base optionnelle (`rv-base.css`), vitrine HTML. Retirés : l'ancienne vitrine Next.js et `dist/tokens.css` (obsolète, toujours servi par les anciens tags).
- **v1.1.0** — mode sobre sombre, tokens de la planche (traits, arrondis, verre).
- **v1.0.0** — palette v1 (clair, sombre, sobre).
