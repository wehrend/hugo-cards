# Hugo Cards

A course and documentation theme for [Hugo](https://gohugo.io), forked from
[Hugo Book](https://github.com/alex-shpak/hugo-book) by Alex Shpak.

![Screenshot](https://raw.githubusercontent.com/wehrend/hugo-cards/main/images/screenshot.png)

## What's different from Hugo Book

- **Card-grid home page**: every page or section with `overview: true` appears as a card,
  with its SVG `icon` and `summary`.
- **Course overview pages**: an overview page with `category: "x"` automatically lists all
  pages of that category as numbered lesson cards.
- **Page icons**: `icon: "svg/foo.svg"` (from `assets/`) is rendered inline in the page header
  and on cards.
- **Configurable home text**: title and intro come from `content/<lang>/_index.md`.
- **Learning paths**: ordered, collapsible paths through your courses, defined in
  `data/paths.yaml`, with optional per-reader progress tracking. See [Learning paths](#learning-paths).

**Demo:** [wehrend.github.io](https://wehrend.github.io/) (a site built with Hugo Cards)

## Try the example site

    cd exampleSite && hugo server --themesDir ../..

- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Menu](#menu)
- [Blog](#blog)
- [Configuration](#configuration)
- [Shortcodes](#shortcodes)
- [Versioning](#versioning)
- [Contributing](#contributing)

## Features

- Clean simple design
- Light and Mobile-Friendly
- Multi-language support
- Customisable
- Zero initial configuration
- Handy shortcodes
- Comments support
- Simple blog and taxonomy
- Primary features work without JavaScript
- Dark Mode

## Requirements

- Hugo 0.158 or higher
- Hugo extended version, [Installation Instructions](https://gohugo.io/installation/)
- [Dart Sass](https://gohugo.io/functions/css/sass/#dart-sass) available as `sass` in your `PATH`
  (LibSass is deprecated in Hugo; see `BookSassTranspiler` below if you still need it)

## Installation

### Install as git submodule

Navigate to your hugo project root and run:

```
git submodule add https://github.com/wehrend/hugo-cards themes/hugo-cards
```

Then run hugo (or set `theme = "hugo-cards"`/`theme: hugo-cards` in configuration file)

```
hugo server --minify --theme hugo-cards
```

### Install as hugo module

You can also add this theme as a Hugo module instead of a git submodule.

Start with initializing hugo modules, if not done yet:

```
hugo mod init github.com/repo/path
```

Navigate to your hugo project root and add [module] section to your `hugo.toml`:

```toml
[module]
[[module.imports]]
path = 'github.com/wehrend/hugo-cards'
```

Then, to load/update the theme module and run hugo:

```sh
hugo mod get -u
hugo server --minify
```

### Creating site from scratch

Below is an example on how to create a new site from scratch:

```sh
hugo new site mydocs; cd mydocs
git init
git submodule add https://github.com/wehrend/hugo-cards themes/hugo-cards
cp -R themes/hugo-cards/exampleSite/content/en/* ./content
```

```sh
hugo server --minify --theme hugo-cards
```

## Menu

By default, the theme will render pages from the `content/docs` section as a menu in a tree structure.  
You can set `title` and `weight` in the front matter of pages to adjust the order and titles in the menu, as well as other parameters to hide or alter urls in the menu. You can choose which folder to use for generating menu with `BookSection` configuration parameter.

## Blog

A simple blog is supported in the section `posts`.  
A blog is not the primary usecase of this theme, so it has only minimal features.

## Configuration

### Site Configuration

There are a few configuration options that you can add to your `hugo.toml` file.  
You can also see the `yaml` example [here](https://github.com/alex-shpak/hugo-book/blob/main/exampleSite/hugo.yaml) (Hugo Book).

```toml
# (Optional) Set Google Analytics if you use it to track your website.
# Always put it on the top of the configuration file, otherwise it won't work
googleAnalytics = "UA-XXXXXXXXX-X"

# (Optional) If you provide a Disqus shortname, comments will be enabled on
# all pages.
disqusShortname = "my-site"

# (Optional) Set this to true if you use capital letters in file names
disablePathToLower = true

# (Optional) Set this to true to enable 'Last Modified by' date and git author
#  information on 'doc' type pages.
enableGitInfo = true

# (Optional) Theme is intended for documentation use, therefore it doesn't render taxonomy.
# You can remove related files with config below
disableKinds = ['taxonomy', 'taxonomyTerm']

[params]
  # (Optional, default light) Sets color theme: light, dark or auto.
  # Theme 'auto' switches between dark and light modes based on browser/os preferences. With plugins/themes added there are more themes.
  BookTheme = 'light'

  # (Optional, default false) Shows a switch Auto / Light / Dark in the menu below the language selector.
  # Only with an 'auto' theme (e.g. 'auto', 'catppuccin-auto'). The choice is stored in the browser.
  # In dark mode, content images (except jpg/webp photos) get a light background, so diagrams drawn
  # for a light page stay readable; AsciiDoc code highlighted by Rouge with inline styles is inverted.
  BookThemeToggle = false

  # (Optional, default true) Controls table of contents visibility on right side of pages.
  # Start and end levels can be controlled with markup.tableOfContents setting.
  # You can also specify this parameter per page in front matter.
  BookToC = true

  # (Optional, default true) Overview pages (overview = true) never show a ToC. By default they still keep
  # the empty ToC column, so their content has the same width as on lesson pages.
  # Set to false to let overview pages use the full width instead.
  BookOverviewKeepWidth = true

  # (Optional, default true) Show the list of all categories and tags on the right side of the blog post list.
  # Set to false to hide it.
  BookPostsTaxonomy = true

  # (Optional, default none) Set the path to a logo for the book. If the logo is
  # /static/logo.png then the path would be 'logo.png'
  BookLogo = 'logo.png'

  # (Optional, default 'favicon.png') Set the path to a favicon for the site.
  # If the favicon is in /static/custom.svg, then the path would be 'custom.svg'.
  BookFavicon = 'favicon.png'

  # (Optional, default docs) Specify section of content to render as menu
  # You can also set value to "*" to render all sections to menu
  BookSection = 'docs'

  # (Optional, default none) Set template for commit link for the page. Requires enableGitInfo.
  # When set enabled 'Last Modified' and a link to the commit in the footer of the page.
  # Param is executed as template using .Site, .Page and .GitInfo as context.
  BookLastChangeLink = 'https://github.com/wehrend/hugo-cards/commit/{{ .GitInfo.Hash }}'

  # (Optional, default none) Set template for edit page link.
  # When set enabled 'Edit this page' link in the footer of the page.
  # Param is executed as template using .Site, .Page and .Path as context.
  BookEditLink = 'https://github.com/wehrend/hugo-cards/edit/main/exampleSite/{{ .Path }}'

  # (Optional, default 'January 2, 2006') Configure the date format used on the pages
  # - In git information
  # - In blog posts
  # https://gohugo.io/functions/time/format/
  BookDateFormat = 'January 2, 2006'

  # (Optional, default true) Enables search function with flexsearch,
  # Index is built on fly, therefore it might slowdown your website.
  # Configuration for indexing can be adjusted in i18n folder per language.
  BookSearch = true

  # (Optional, default true) Enables comments template on pages
  # By default partials/docs/comments.html includes Disqus template
  # See https://gohugo.io/content-management/comments/#configure-disqus
  # Can be overwritten by same param in page frontmatter
  BookComments = true

  # /!\ This is an experimental feature, might be removed or changed at any time
  # (Optional, experimental, default false) Enables portable links and link checks in markdown pages.
  # Portable links meant to work with text editors and let you write markdown without {{< relref >}} shortcode
  # Theme will print warning if page referenced in markdown does not exists.
  BookPortableLinks = true

  # /!\ This is an experimental feature, might be removed or changed at any time
  # (Optional, experimental, default false) Enables service worker that caches visited pages and resources for offline use.
  BookServiceWorker = true

  # (Optional, default 'dartsass') Sass transpiler used for the theme stylesheet.
  # Set to 'libsass' only if Dart Sass is not installed. LibSass is deprecated in Hugo
  # and will be removed in a future release.
  BookSassTranspiler = 'dartsass'
```

### Sitemap Configuration (addendum)

To ensure Hugo generates a valid XML sitemap alongside an HTML sitemap view rather than unintended HTML dumps, configure the output formats in your `config.toml`:

```toml
[outputs]
  home = ["HTML", "RSS", "SITEMAP", "sitemaphtml"]
  section = ["HTML", "RSS", "SITEMAP"]
  page = ["HTML", "RSS"]

[outputFormats]
  [outputFormats.SITEMAP]
    mediaType = "application/xml"
    baseName = "sitemap"
    isPlainText = true
    notAlternative = false
  
  [outputFormats.sitemaphtml]
    name = "sitemaphtml"
    mediaType = "text/html"
    baseName = "/sitemap"
    isPlainText = false
    notAlternative = true
    permalinkable = true

### Multi-Language Support

Theme supports Hugo's [multilingual mode](https://gohugo.io/content-management/multilingual/), just follow configuration guide there. You can also tweak search indexing configuration per language in `i18n` folder.

### Page Configuration

You can specify additional params in the front matter of individual pages:

```toml
# Set type to 'docs' if you want to render page outside of configured section or if you render section other than 'docs'
type = 'docs'

# Set page weight to re-arrange items in file-tree menu.
weight = 10

# (Optional) Set to 'true' to mark page as flat section in file-tree menu.
bookFlatSection = false

# (Optional) Set to hide nested sections or pages at that level. Works only with file-tree menu mode
bookCollapseSection = true

# (Optional) Set true to hide page or section from side menu.
bookHidden = false

# (Optional) Set 'false' to hide ToC from page
bookToC = true

# (Optional) Mark the page as an overview page: it is shown as a card on the landing page,
# lists the lessons of its category, and never shows a ToC
overview = false

# (Optional) If you have enabled BookComments for the site, you can disable it for specific pages.
bookComments = true

# (Optional) Set to 'true' to exclude page from search index.
bookSearchExclude = false

# (Optional) Set explicit href attribute for this page in a menu.
bookHref = ''

# /!\ This is an experimental feature, might be removed or changed at any time
# (Optional) Set an icon for the menu entity of the page, icons are discovered from `assets/icons` folder.
bookIcon = 'calendar'
```

### Learning paths

Learning paths guide readers through several courses in a fixed order. They are rendered on the home
page as collapsible cards: a path opens into a numbered step timeline, each course opens into its
lesson list. No JavaScript is needed for this part.

Define them in `data/paths.yaml`:

```yaml
- id: electronics                     # used for the anchor #path-electronics
  title: { en: "Electronics to embedded", de: "Von der Elektronik zu Embedded" }
  goal:  { en: "From voltage to interrupts", de: "Von der Spannung bis zu Interrupts" }
  open: false                         # optional: render expanded
  steps:
    - /pages/electronics-100          # one course per step …
    - [/pages/adc-dac, /pages/cpp-00] # … or several, shown side by side
    - /pages/interrupts
```

- `title` and `goal` can be plain strings (single-language sites) or maps keyed by language code.
  Missing languages fall back to the default content language, then `en`.
- Steps are page paths as used by `site.GetPage`. Pages that do not exist in the current language
  (drafts, missing translations, typos) are skipped; numbering and course counts adjust.
- A course with `category` lists all pages of that category as lessons (the same rule as course
  overview pages). A page without `category` counts as a single-page course.

Embed paths anywhere in content with the shortcode:

```
{{</* learning-paths */>}}
{{</* learning-paths id="electronics" open=true */>}}
```

or in templates with `{{ partial "cards/learning-paths.html" (dict "id" "electronics") }}`.

**Progress tracking.** Lessons get a "Mark as done" button; path and course cards then show
`3/8` or `✓`. Progress is stored in the reader's browser (`localStorage`, key `hugo-cards-progress`),
never sent anywhere, and shared between languages (lessons are identified by Hugo's
`.TranslationKey`, so set a common `translationKey` if translated pages live under different paths).

Configuration (all optional):

```toml
[params.learningPaths]
  data = "paths"     # name of the data file in data/
  home = true        # render paths on the home page
  progress = true    # "Mark as done" buttons and progress badges
```

Styles live in `assets/_learning-paths.scss`; override them in `assets/_custom.scss`.
Labels are translated via `i18n/` (`learningPathCourses`, `learningPathOpenCourse`,
`learningPathMarkDone`, `learningPathDone`).

### Partials

There are layout partials available for you to easily override components of the theme in `layouts/partials/`.

In addition to this, there are several empty partials you can override to easily add/inject code.

| Empty Partial                                      | Placement                                   |
| -------------------------------------------------- | ------------------------------------------- |
| `layouts/partials/docs/inject/head.html`           | Before closing `<head>` tag                 |
| `layouts/partials/docs/inject/body.html`           | Before closing `<body>` tag                 |
| `layouts/partials/docs/inject/footer.html`         | After page footer content                   |
| `layouts/partials/docs/inject/menu-before.html`    | At the beginning of `<nav>` menu block      |
| `layouts/partials/docs/inject/menu-after.html`     | At the end of `<nav>` menu block            |
| `layouts/partials/docs/inject/content-before.html` | Before page content                         |
| `layouts/partials/docs/inject/content-after.html`  | After page content                          |
| `layouts/partials/docs/inject/toc-before.html`     | At the beginning of table of contents block |
| `layouts/partials/docs/inject/toc-after.html`      | At the end of table of contents block       |

### Extra Customisation

| File                     | Description                                                                           |
| ------------------------ | ------------------------------------------------------------------------------------- |
| `static/favicon.png`     | Override default favicon                                                              |
| `assets/_custom.scss`    | Customise or override scss styles                                                     |
| `assets/_variables.scss` | Override default SCSS variables                                                       |
| `assets/_fonts.scss`     | Replace default font with custom fonts (e.g. local files or remote like google fonts) |
| `assets/mermaid.json`    | Replace Mermaid initialization config                                                 |
| `assets/katex.json`      | Replace KaTeX initialization config                                                   |

### Plugins

There are a few features implemented as pluggable `scss` styles. Usually these are features that don't make it to the core but can still be useful.

| Plugin                            | Description                                                 |
| --------------------------------- | ----------------------------------------------------------- |
| `assets/plugins/_numbered.scss`   | Makes headings in markdown numbered, e.g. `1.1`, `1.2`      |
| `assets/plugins/_scrollbars.scss` | Overrides scrollbar styles to look similar across platforms |
| `assets/plugins/_themes.scss`     | Experimental: Extra color themes                            |

To enable plugins, add `@import "plugins/{name}";` to `assets/_custom.scss` in your website root.

### Hugo Internal Templates

There are a few hugo templates inserted in `<head>`

- [Google Analytics](https://gohugo.io/templates/embedded/#google-analytics)
- [Open Graph](https://gohugo.io/templates/embedded/#open-graph)

To disable Open Graph inclusion you can create your own empty file `/layouts/partials/opengraph.html`.
In fact almost empty not quite empty because an empty file looks like absent for HUGO. For example:

```
<!-- -->
```

## Shortcodes

The shortcodes are inherited from Hugo Book; their documentation lives in the Hugo Book demo:

- [Buttons](https://hugo-book-demo.netlify.app/docs/shortcodes/buttons/)
- [Columns](https://hugo-book-demo.netlify.app/docs/shortcodes/columns/)
- [Details](https://hugo-book-demo.netlify.app/docs/shortcodes/details/)
- [Hints](https://hugo-book-demo.netlify.app/docs/shortcodes/hints/)
- [KaTeX](https://hugo-book-demo.netlify.app/docs/shortcodes/katex/)
- [Mermaid](https://hugo-book-demo.netlify.app/docs/shortcodes/mermaid/)
- [Steps](https://hugo-book-demo.netlify.app/docs/shortcodes/steps/)
- [Tabs](https://hugo-book-demo.netlify.app/docs/shortcodes/tabs/)

By default, Goldmark trims unsafe outputs which might prevent some shortcodes from rendering. It is recommended to set `markup.goldmark.renderer.unsafe=true` if you encounter problems.

```toml
[markup.goldmark.renderer]
  unsafe = true
```

If you are using `config.yaml` or `config.json`, consult the [configuration markup](https://gohugo.io/getting-started/configuration-markup/)

## Versioning

This theme follows a simple incremental versioning. e.g. `v1.0.0`, `v2.0.0` and so on. Releases will happen on breaking changes.

If you want lower maintenance, use one of the released versions. If you want to live on the bleeding edge of changes, you can use the `main` branch and update your website when needed, this also the default branch.

## Contributing

### Credits

Based on [Hugo Book](https://github.com/alex-shpak/hugo-book) by Alex Shpak and its [contributors](https://github.com/alex-shpak/hugo-book/graphs/contributors).

Contributions are welcome and I will review and consider pull requests.  
Primary goals are:

- Keep it simple.
- Keep minimal (or zero) default configuration.
- Avoid interference with user-defined layouts.
- Avoid using JS if it can be solved by CSS.

Feel free to open issues if you find missing configuration or customisation options.
