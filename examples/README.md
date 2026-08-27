# Ready-made `.gitattributes` examples

Pick the file that matches your project, copy its contents into a file named `.gitattributes` at the root of your repository, and delete the lines that do not apply.
Every rule is commented with what it excludes and why, and every file starts by listing what Linguist already excludes by default — so you do not copy redundant rules.

How the attributes work, and how to verify your rules with `git check-attr`, is in the [main README](../README.md).

| File | Use it if your project is... |
|---|---|
| [node-typescript.gitattributes](node-typescript.gitattributes) | A Node.js or TypeScript app or library — covers build output, coverage reports, codegen. |
| [python.gitattributes](python.gitattributes) | A Python app or library — covers migrations and copied-in code; lockfiles are already handled. |
| [data-science.gitattributes](data-science.gitattributes) | Notebooks and datasets — the notebook-JSON problem and why data files need no rules. |
| [go.gitattributes](go.gitattributes) | A Go module — usually needs nothing; covers the rare legacy-codegen exceptions. |
| [rust.gitattributes](rust.gitattributes) | A Rust crate — usually needs nothing; covers committed bindgen/cbindgen output. |
| [java-kotlin.gitattributes](java-kotlin.gitattributes) | A Java or Kotlin project — wrappers are already handled; covers committed codegen. |
| [dotnet.gitattributes](dotnet.gitattributes) | A .NET solution, including Blazor — covers wwwroot libraries, EF Core migrations, committed WASM publishes, and why .razor shows as HTML. |
| [php.gitattributes](php.gitattributes) | A PHP or Laravel app — covers committed front-end builds and IDE helper files. |
| [ruby.gitattributes](ruby.gitattributes) | A Ruby or Rails app — covers db/schema.rb and committed asset builds. |
| [frontend-framework.gitattributes](frontend-framework.gitattributes) | A React/Vue/Svelte/Next/Astro-style app — covers codegen suffixes, committed builds, and static exports. |
| [legacy-bootstrap-jquery.gitattributes](legacy-bootstrap-jquery.gitattributes) | A pre-bundler site with committed Bootstrap/jQuery/theme assets — covers what the generous defaults still miss. |
| [monorepo.gitattributes](monorepo.gitattributes) | Several packages in one repo — nested docs/ and examples/ are NOT excluded by default. |
| [docs-heavy.gitattributes](docs-heavy.gitattributes) | Mostly documentation — honest about the fact that prose never counts anyway. |
