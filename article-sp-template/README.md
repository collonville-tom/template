# Article & Présentation Template (autonome, sans parent)

Modèle Maven + Asciidoctor **autonome** (sans POM parent externe) permettant de produire **3 formats** à partir d'une même source `.adoc` tout en séparant strictement le contenu de la mise en forme :

- **Slides Reveal.js** → `target/docs/slides/<artifactId>-<version>/`
- **Site HTML5** (autonome, CSS embarqué) → `target/docs/sites/<artifactId>-<version>/`
- **PDF** → `target/docs/pdf/<artifactId>-<version>/`

## Structure

```text
.
├── pom.xml                        # Configuration Maven autonome + sélection des thèmes
├── settings.xml                   # Configuration Maven optionnelle
├── src/
│   ├── template-presentation.adoc # Contenu pur (sans couplage de thème)
│   └── img/                       # Images du document (référencées via :imagesdir: ./img)
└── themes/
    ├── architect-light/           # Thème éditorial clair (ardoise / indigo / ambre)
    │   ├── slides.css             # Surcouche Reveal.js
    │   ├── site.css               # Feuille de style HTML5 complète
    │   └── pdf-theme.yml          # Thème Asciidoctor PDF
    ├── blueprint-dark/            # Thème ingénierie sombre (bleu nuit / cyan / ambre)
    │   ├── slides.css
    │   ├── site.css
    │   └── pdf-theme.yml
    └── zen/                       # Thème inspiré de la charte Zen (Nunito/Open Sans, rouge/framboise)
        ├── slides.css
        ├── site.css
        └── pdf-theme.yml
```

## Thèmes disponibles

| Thème | Slides Reveal.js | Site HTML5 | PDF |
|---|---|---|---|
| `architect-light` *(défaut)* | Clair, hiérarchie large, alignement gauche pour la projection | Éditorial clair, confort de lecture longue (`860px`) | Document A4 imprimable, filets indigo, en-tête/pied paginé |
| `blueprint-dark` | Sombre bleu nuit avec grille blueprint, accents cyan/ambre | Mode sombre technique à contraste doux | Fiche technique imprimable : bandeau d'en-tête bleu nuit, accents cyan/ambre sur page blanche lisible |
| `zen` | Charte Zen : fond blanc aéré, Nunito Bold / Open Sans, pastille & puces rouge-framboise (`#B31852` → `#EE2238`), tableaux bleus ; rôles de slides section optionnels (`[.zen-section]`, `[.zen-section-blue]`, `[.zen-section-yellow]`, `[.zen-section-purple]`, `[.zen-section-green]`) | Cartes blanches ombrées, typographie Nunito / Open Sans, pastilles & accents `#EE2238`, palette d'admonitions 5 couleurs | Document A4 blanc épuré, titres `#000000`, texte `#1E1E1E`, filets et puces `#EE2238`, en-têtes tableaux bleus |

## Générer les documents

```bash
# Build avec le thème configuré dans pom.xml (architect-light par défaut)
mvn clean process-resources
```

*(En hors-ligne une fois les dépendances en cache : `mvn process-resources -o`.)*

## Changer de thème

### 1. Changer le thème globalement (les 3 formats ensemble)

**Dans `pom.xml` :**
```xml
<properties>
  <tc.theme>blueprint-dark</tc.theme>
</properties>
```

**Ou ponctuellement en ligne de commande :**
```bash
mvn process-resources -Dtc.theme=blueprint-dark
```

### 2. Choisir un thème différent par format

Chaque format dispose de sa propre propriété (`tc.theme.slides`, `tc.theme.site`, `tc.theme.pdf`) qui hérite de `tc.theme` par défaut mais peut être surchargée indépendamment.

Exemple : **slides sombres** pour la projection, **site et PDF clairs** pour la lecture/impression :

**Dans `pom.xml` :**
```xml
<properties>
  <tc.theme>architect-light</tc.theme>
  <tc.theme.slides>blueprint-dark</tc.theme.slides>
  <!-- Optionnel : surcharger aussi le site ou le PDF -->
  <!-- <tc.theme.site>blueprint-dark</tc.theme.site> -->
  <!-- <tc.theme.pdf>blueprint-dark</tc.theme.pdf> -->
</properties>
```

**Ou en ligne de commande :**
```bash
mvn process-resources \
  -Dtc.theme=architect-light \
  -Dtc.theme.slides=blueprint-dark
```

> **Note :** Ne pas déclarer `:customcss:` ou `:stylesheet:` directement dans les fichiers `.adoc` afin de laisser Maven piloter les thèmes proprement.

## Ajouter un nouveau thème

1. Créer un répertoire `themes/<nom-du-theme>/` (par exemple en dupliquant `themes/architect-light/`).
2. Adapter les fichiers souhaités :
   - `slides.css` : surcharge les variables CSS natives `--r-*` de Reveal.js 5.x et les blocs Asciidoctor. Les fichiers placés dans `themes/<nom-du-theme>/assets/` sont automatiquement copiés dans `theme/assets/` côté slides.
   - `site.css` : feuille de style HTML5 embarquée directement dans la page générée (`linkcss=false`).
   - `pdf-theme.yml` : thème Asciidoctor PDF héritant de `default-with-font-fallbacks`.
3. Activer le thème via `<tc.theme><nom-du-theme></tc.theme>` (ou uniquement sur un format donné si le thème est mono-format, par ex. un dossier ne contenant que `slides.css` utilisé avec `<tc.theme.slides>`).
