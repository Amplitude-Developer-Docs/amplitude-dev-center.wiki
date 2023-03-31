This is repo for the [Amplitude Developer Docs](https://docs.developers.amplitude.com)

## About

We use [Material for MkDocs](https://github.com/squidfunk/mkdocs-material) to create our docs.

If you have any questions, comments, or concerns open an issue.

## Contribute

Anyone can suggest changes to the docs. Just open a PR with your changes! See our [contribution guide](https://github.com/Amplitude-Developer-Docs/amplitude-dev-center/blob/main/CONTRIBUTING.md) to get started.

## Install

Install Material with pip. To install the link checker and Vale locally, you need brew and npm too.

### 1. Install Material

This command installs almost every dependency.

`pip install mkdocs-material`

### 2. Install Git Revision Plugin

`pip install mkdocs-git-revision-date-plugin`

### 3. (Optional, but highly encouraged) Install markdown-link-check

We use [markdown-link-check](https://github.com/tcort/markdown-link-check) to check for broken links. Megalinter picks up broken links when you open a PR, and you must fix them before merging, so it's best to catch them locally first. 

You have a couple of options for installing it, so check out the [markdown-link-check docs](https://github.com/tcort/markdown-link-check#installation) for instructions.

After you've installed it, you have two options for checking a file locally:

- Run `markdown-link-check -c .markdown-link-check.json path/to/file`
- Use the `linkcheck.sh` script included in the repo: `bash linkcheck.sh path/to/file`

Both of these commands do the same thing. 

### 4. (Optional, but highly encouraged) Install Vale CLI

Vale is a style linter we use to help enforce consistency and accessibility in our docs. Our style guide config is included in this repo. To use the linter, you need to install Vale.

`brew install vale`

After it's installed, you can run Vale in the terminal. See [Vale docs](https://docs.errata.ai/vale/cli). You can also install the plugin for your editor:

  - [Atom](https://github.com/errata-ai/vale-atom)
  - [VS Code](https://github.com/errata-ai/vale-vscode)
  - [Vim](https://github.com/dense-analysis/ale)
  - [Sublime](https://github.com/errata-ai/SubVale)

The changes Vale flags are mostly suggestions, but please make an effort to address problems. The closer we stick to the style guide, the better the docs are.

### 4. (Optional, but highly encouraged) Install vscode-drawio

vscode-drawio is a VS Code plugin that enables you to create and edit diagrams in VS Code without saving and pasting png files created by other diagramming applications like Lucidchart so that you don't need to store a local png and an editable version and manage the two separately. Even better you can save your diagram, refresh the local server and see the updated image.

- Install [vscode-drawio](https://marketplace.visualstudio.com/items?itemName=eightHundreds.vscode-drawio) to your VS Code.
- Create a digram with suffix `.drawio.svg`. Or you can see existing [an existing example](https://github.com/Amplitude-Developer-Docs/amplitude-dev-center/blob/main/docs/assets/images/experiment/evaluation-implementation.drawio.svg)

## Write and publish

### 1. Get the repo

- **Ampliteers**: Clone the repo: `git clone https://github.com/Amplitude-Developer-Docs/amplitude-dev-center.git`. If you aren't on the team, request access in the #dev-doc-requests channel. Note that this repo is **PUBLIC** and opening a pull request makes your content **PUBLIC**. If you are working on a secret feature, reach out in the #dev-doc-requests channel. 
- **Everyone else:** Fork the repo.

### 2. Create a branch and make your changes

See our [formatting cheatsheet](/formatting-cheatsheet.md) for help with our most frequently used formatting elements.

### 3. Run a local server and preview your changes

Preview changes locally using `mkdocs serve`

When you're ready, open a PR against main. Fill out the pull request template the best you can.

> :pushpin: The files in the repo make use of [Insiders](https://squidfunk.github.io/mkdocs-material/insiders/) features. If you don't have Insiders, you can still build, but some [features](https://squidfunk.github.io/mkdocs-material/insiders/#available-features) won't render in your build. You will see them on the preview site when you open a PR.

### 4. Merge

Merge. After your PR is approved, you can merge it if you have write access. If you don't, then someone on the team will merge for you.  Merging to `main` publishes to the website.

## Resources

- [Contribution Guide](https://github.com/Amplitude-Developer-Docs/amplitude-dev-center/blob/main/CONTRIBUTING.md)
- [Material Docs](https://squidfunk.github.io/mkdocs-material/)
- [Markdown Link Check](https://github.com/tcort/markdown-link-check)
- [Vale Docs](https://docs.errata.ai/)

## Known issues and hacks I don't feel bad about

- **Three mkdocs config files**. Because of the way Insiders and config inheritance work, I had to make a config file for people who don't have Insiders and one for the build bot (which does have Insiders). This was intentional. Site builds should always use `insiders.mkdocs.yml`. If you want to know more, read the dissertation I wrote in `insiders.mkdocs.yml`. There is a third config file `insiders.local.build.yml` which is identical to `insiders.mkdocs.yml`, but disables the plugins that slow down builds significantly, such as privacy and glightbox. None of this should affect casual contributors who don't use Insiders locally.
- **Column CSS classes**. Markdown tables are easier to write than HTML tables. However, column width is set by the width of the contents in the first cell for each column. This can lead to too-narrow column widths in some data tables (especially param tables). Because you can add HTML to markdown, I created some CSS classes to manually set the width in cases where it makes sense. Just wrap the contents of the column's table heading with a `<div class="big-column">` (180px) or <div class="med-column"> (100px) as needed. See `docs/stylesheets/extra.css` and search for "column width classes" for an explanation and the classes.
- **Unsupported language syntax highlighting**. The project uses Pygments for code syntax highlighting. As with all highlighters, some languages aren't supported. If you can't find your language supported in [this list](https://pygments.org/languages/), you can either write your own, or just use the closest thing you can.
