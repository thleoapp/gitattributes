# Fix your GitHub language stats with `.gitattributes`

The colored bar on your GitHub profile and repositories says what languages you write.
It is often wrong - not because GitHub is broken, but because it has to guess.
A small text file called `.gitattributes` lets you stop the guessing.

This guide explains how, step by step. No prior knowledge needed.
Everything here is checked against the official [Linguist](https://github.com/github-linguist/linguist) documentation and source code - the library GitHub uses to detect languages.

## What is `.gitattributes`?

`.gitattributes` is a plain text file that lives in your repository, usually at the root.
It is a general git feature, not a GitHub invention.
Each line matches some files and gives them attributes: git itself uses it to control line endings (`* text=auto`), custom diffs, and files to skip when exporting archives (`export-ignore`).

GitHub's language detector, Linguist, reads the same file and looks for five attributes whose names start with `linguist-`.
Those five are what this guide is about.

The file changes nothing about your code. It is metadata: tools read it and act on it, your source files stay untouched.

## How your language bar is calculated - and why it is often wrong

Verified from Linguist's docs ([how-linguist-works.md](https://github.com/github-linguist/linguist/blob/main/docs/how-linguist-works.md)):

- Linguist analyzes the **default branch** only (usually `main`).
- The percentages are **bytes** of code per language - not files, not lines, not commits.
- Only languages of type **programming** or **markup** count. Languages typed as `data` (JSON, YAML, SQL, CSV…) or `prose` (Markdown, AsciiDoc, reStructuredText…) are excluded by default.
- Files Linguist decides are **vendored** (third-party), **generated** (machine-written), or **documentation** are excluded by default.

Because it counts bytes, a few large files you did not really write can swamp everything you did write. Common causes:

- **A committed library.** One bundled `chart.js` can outweigh your entire application.
- **Generated output.** A compiled JS bundle, generated API clients, scaffolded code.
- **Jupyter notebooks.** A notebook is stored as JSON, including cell outputs and embedded images, and "Jupyter Notebook" is a markup language in Linguist - so it counts, byte for byte. A few notebooks with plots can dominate a repository.

One popular myth to clear up: **Markdown cannot swamp your stats.**
Markdown, AsciiDoc, and reStructuredText are `prose` languages and are never counted.
If you saw advice to mark `*.md` as vendored "to fix your stats" - it does nothing for stats. Skip it.

## The five attributes

All semantics below are from Linguist's [overrides.md](https://github.com/github-linguist/linguist/blob/main/docs/overrides.md).

### `linguist-vendored` - "I did not write this"

Excludes the matched files from language stats. For third-party code you commit into your repository.

```gitattributes
assets/vendor/** linguist-vendored
```

### `linguist-generated` - "a machine wrote this"

Excludes the matched files from language stats **and** hides them in diffs, so pull requests stay readable.

```gitattributes
src/generated/** linguist-generated
```

### `linguist-documentation` - "this is documentation"

Excludes the matched files from language stats. Useful for code that only exists to document something: sample snippets, a docs website's scripts.

```gitattributes
website/** linguist-documentation
```

### `linguist-detectable` - "count this even though you normally wouldn't"

Includes files in stats even when their language is a `data` or `prose` type that Linguist skips by default.
For example, hardware projects can make their board files count:

```gitattributes
*.kicad_pcb linguist-detectable
```

One hard limit, straight from the docs: a language Linguist does not know **can never appear** in stats, even with `linguist-language` plus `linguist-detectable`.

### `linguist-language=NAME` - "you classified this wrong"

Forces the matched files to be classified (and syntax-highlighted) as `NAME`.

```gitattributes
*.es linguist-language=JavaScript
```

Rules for the name: it must be a language Linguist knows, it is case-insensitive, aliases work (`js`, `JS`, and `JAVASCRIPT` are all JavaScript), and spaces in a name become hyphens (`OpenStep Property List` → `OpenStep-Property-List`).

Use this one only for genuine misclassification (for example, C-family `.h` headers detected as the wrong language).
Do **not** use it to relabel data as code - see the notebook warning below.

#### A worked example: this repository

The files in [`examples/`](examples/) are named like `python.gitattributes` - but Linguist only recognizes the "Git Attributes" language by the exact filename `.gitattributes` (its languages.yml entry lists that one filename and no extensions), so GitHub would show them as plain text.
This repository's own [`.gitattributes`](.gitattributes) fixes that with the very attribute it teaches:

```gitattributes
examples/*.gitattributes linguist-language=Git-Attributes
```

Note the two rules from above in action: the space in "Git Attributes" becomes a hyphen, and because Git Attributes is a data-type language, this changes syntax highlighting only - the files were never going to count toward stats either way.

### Undoing a default with `-`

A leading minus removes an attribute. This is how you tell Linguist to count something it excludes by default:

```gitattributes
docs/formatter.rb -linguist-documentation
```

## What is already excluded - do not repeat these

Linguist ships long default lists ([vendor.yml](https://github.com/github-linguist/linguist/blob/main/lib/linguist/vendor.yml), [documentation.yml](https://github.com/github-linguist/linguist/blob/main/lib/linguist/documentation.yml), [generated.rb](https://github.com/github-linguist/linguist/blob/main/lib/linguist/generated.rb)). Rules you never need to write include:

- **Vendored by default:** `node_modules/`, `vendor/`, `dist/`, `cache/`, `testdata/`, `bower_components/`, `third_party/`, TypeScript declaration files (`*.d.ts`), `*.min.js` / `*.min.css`, common bundled libraries (jQuery, Bootstrap, and many more), Gradle and Maven wrapper scripts, `.github/`, `.vscode/`, and `.gitattributes` itself.
- **Documentation by default:** a root-level `docs/` folder, root-level `examples/`, `demos/`, `samples/`, `man/`, any-level `Documentation/` and `javadoc/`, plus README, LICENSE, CHANGELOG, CONTRIBUTING and similar files. Note: `docs/` only matches at the repository **root** - a nested `packages/foo/docs/` is not covered (see the monorepo example).
- **Generated by default:** lockfiles (`package-lock.json`, `npm-shrinkwrap.json`, `pnpm-lock.yaml`, `bun.lock`, `deno.lock`, `composer.lock`, `Cargo.lock`, `poetry.lock`, `uv.lock`, `Pipfile.lock`, `Gopkg.lock`, `flake.lock`, and more), minified JS/CSS (average line longer than 110 characters), source maps, JS/CSS ending in a `sourceMappingURL` comment, Go files whose first lines start with `// Code generated`, protocol-buffer compiler output with its standard header, .NET `*.Designer.cs`, `__generated__/` folders, and `htmlcov/` coverage reports.
- **Never counted anyway:** `data` and `prose` languages - JSON, YAML, TOML, XML, SQL, CSV, SVG, Markdown, AsciiDoc, reStructuredText, plain text. That also covers `yarn.lock` (classified as YAML), `Gemfile.lock`, `go.mod`, and `go.sum`, which are all data-typed.

A redundant rule does no harm, but it teaches the next reader the wrong lesson. Write rules only for what the defaults miss.

## Writing your own, step by step

**1. See what GitHub thinks you wrote.**
On your repository page, look at the language bar. Click a language name to search for the files counted as it.
Caveat from Linguist's own troubleshooting docs: this click runs a code search, and search has its own limits and does not honor `linguist-language` overrides, so the list can be incomplete or differ from the bar.

**2. Create the file.**
At the root of your repository, create a file named exactly `.gitattributes` (leading dot, no extension).

**3. Add rules.**
One rule per line: a path pattern, a space, then attributes. Patterns look like `.gitignore` patterns, with one trap: a bare directory pattern with a trailing slash (`docs/`) matches nothing here. To cover a folder and everything in it, write `docs/**`. Paths are relative to where the `.gitattributes` file sits.

```gitattributes
assets/vendor/** linguist-vendored
src/generated/** linguist-generated
docs/generate_api_docs.py -linguist-documentation
```

Pick a ready-made starting point from [`examples/`](examples/) for your kind of project.

**4. Verify locally before you push.**
Git itself can tell you what your rules do. Run `git check-attr` from the repository root:

```console
$ git check-attr linguist-vendored -- assets/vendor/chart.js
assets/vendor/chart.js: linguist-vendored: set

$ git check-attr linguist-generated -- src/generated/client.ts
src/generated/client.ts: linguist-generated: set

$ git check-attr linguist-documentation -- docs/generate_api_docs.py
docs/generate_api_docs.py: linguist-documentation: unset

$ git check-attr linguist-vendored -- src/app.ts
src/app.ts: linguist-vendored: unspecified
```

How to read the three states:

- `set` - the attribute applies. The file will be excluded (or included, for `linguist-detectable`).
- `unset` - a `-` rule explicitly turned the attribute off for this file.
- `unspecified` - no rule matches. Linguist falls back to its defaults.

Attributes with a value print the value:

```console
$ git check-attr linguist-language -- script.es
script.es: linguist-language: JavaScript
```

To see every attribute affecting one file, use `-a`:

```console
$ git check-attr -a -- assets/vendor/chart.js
assets/vendor/chart.js: linguist-vendored: set
```

**5. Commit and push to your default branch.**
The rules only take effect once `.gitattributes` is committed - and GitHub only analyzes the default branch, so a rule sitting on a feature branch changes nothing.

## Checking the result on GitHub

When you push, GitHub queues a **low-priority background job** to re-analyze your default branch. The result is cached until your next push.

The docs promise no exact timing - only that it "can take a while", especially during busy periods. So: push, wait, refresh later. If the stats still look stale after a long wait, pushing another change triggers a fresh analysis.

## FAQ

**Does this change my code?**
No. `.gitattributes` is metadata. Your source files are byte-for-byte untouched. (Git's non-Linguist attributes like `text=auto` can normalize line endings at commit time, but the five `linguist-*` attributes never modify anything.)

**Does it work on private repositories?**
Linguist's documentation makes no distinction between public and private repositories, so there is nothing repo-visibility-specific to configure.

**Can I use this to game my stats?**
Only up to a point, and dishonesty is visible. These attributes *correct classification*: they stop wrongly-counted bytes from drowning out what you actually wrote. They cannot invent anything - a language Linguist does not know can never appear, and marking files as a language you did not write (`*.txt linguist-language=Rust`) is right there in a public file for anyone to read. Use it to make your stats accurate, not impressive.

**Why should I bother?**
Anyone reading your profile - including recruiters and hiring tools - sees the language bar first. If a committed jQuery bundle makes your Python project "62% JavaScript", that first impression is wrong. Five minutes with a `.gitattributes` file makes it right.

**I marked a file with a warning like "should not use linguist-language on notebooks" - why?**
Because stats count **bytes**. A `.ipynb` file is JSON: cell metadata, outputs, embedded images. `*.ipynb linguist-language=Python` would count all of those megabytes as Python you wrote. See [`examples/data-science.gitattributes`](examples/data-science.gitattributes) for what to do instead.

## Examples and further reading

- [`examples/`](examples/) - ready-made, commented `.gitattributes` files for common project types. Copy one, delete what does not apply, done.
- Upstream Linguist docs, the source of truth for everything on this page:
  - [Overrides](https://github.com/github-linguist/linguist/blob/main/docs/overrides.md)
  - [How Linguist works](https://github.com/github-linguist/linguist/blob/main/docs/how-linguist-works.md)
  - [Troubleshooting](https://github.com/github-linguist/linguist/blob/main/docs/troubleshooting.md)
  - Default lists: [vendor.yml](https://github.com/github-linguist/linguist/blob/main/lib/linguist/vendor.yml), [documentation.yml](https://github.com/github-linguist/linguist/blob/main/lib/linguist/documentation.yml), [generated.rb](https://github.com/github-linguist/linguist/blob/main/lib/linguist/generated.rb), [languages.yml](https://github.com/github-linguist/linguist/blob/main/lib/linguist/languages.yml)

---

This repository is maintained by [thleo](https://thleo.app), where accurate `.gitattributes` coverage improves a developer's profile-confidence score because it makes GitHub language data intentional instead of guessed.
