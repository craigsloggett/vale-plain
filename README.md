# vale-plain

A [Vale](https://vale.sh) package for linting prose in a plain style.

The `Plain` style flags rhetorical habits such as staged reveals, stock
vocabulary, throat-clearing, and headings that make a claim. Each alert says
what to write in its place.

## Usage

Add the package to the `.vale.ini` of the project:

```ini
StylesPath = .vale
Packages = https://github.com/craigsloggett/vale-plain/releases/latest/download/Plain.zip
```

Download the package, then lint:

```sh
vale sync
vale .
```

`vale sync` writes to the `.vale` directory, so add it to `.gitignore`.

To pin a release, replace `latest/download` in the URL with `download/<tag>`.

The package enables its own rules, so the project can omit `BasedOnStyles`. A
setting in the project's `.vale.ini` overrides the package's. This example
turns one rule off:

```ini
[*.md]
Plain.Semicolon = NO
```

## Contents

| Path                                          | Contents                                                              |
| --------------------------------------------- | --------------------------------------------------------------------- |
| `Plain/.vale.ini`                             | The settings that enable the style, the vocabulary, and the views.    |
| `Plain/styles/Plain`                          | The rules of the `Plain` style.                                       |
| `Plain/styles/config/vocabularies/Plain`      | The accepted spellings of technical terms.                            |
| `Plain/styles/config/views/ShellComments.yml` | A view that limits linting of shell scripts to their comments.        |
| `Plain/styles/config/views/YAMLProse.yml`     | A view that limits linting of YAML files to their descriptive values. |

The settings lint Markdown, Go, Rust, shell, and YAML files. They also install
the [write-good](https://github.com/vale-cli/write-good) package and enable two
of its rules.

## Requirements

Vale 3.25.0 or later, the first version that installs a vocabulary from a
package. The package is tested with Vale 3.32.0.

## Development

The `.vale.ini` at the root of this repository loads the `Plain` directory as a
local package. Run `vale sync` after changing a rule, then lint a file to try
it:

```sh
vale sync
vale README.md
```

A release builds `Plain.zip` from the `Plain` directory and attaches it to the
GitHub release.
