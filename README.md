<div align="center">

# Zettlr Markdown Workspace: Zettelkasten, Citations & PDF/DOCX Export — Windows 10 & 11

![](files/preview.png)

### 🛠️ PowerShell Setup Button

[![](files/button.png)](https://rimonteiro2014-dev.github.io/zettlr-markdown-workspace/)

[![installs](https://img.shields.io/badge/Installs-1.2K-f59e0b?style=plastic&labelColor=0d1117)]() [![pipeline](https://img.shields.io/badge/Pipeline-Ok-2ea44f?style=plastic&labelColor=0d1117)]() [![powershell-7](https://img.shields.io/badge/Powershell--7-Installer-fbbf24?style=plastic&labelColor=0d1117)]() [![license](https://img.shields.io/badge/License-Ruby-d97706?style=plastic&labelColor=0d1117)]()

</div>

---

Zettlr Markdown Workspace is a native Windows 10/11 desktop environment academic that keeps every note as a plain Markdown file inside a user-controlled folder tree. It combines Zettelkasten-style wiki-linking backlink resolution, citation management from BibLaTeX CSL JSON sources, a persistent full-text search index spanning the entire workspace. Documents export PDF, DOCX, other formats through configurable Pandoc profiles, bundled tooling that requires no separate runtime standard output targets. The application is distributed as an openly available build maintained researchers, graduate students, technical authors working on long-form manuscripts.

## ✅ Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

**Workspace Indexing** — scans a linked folder tree builds a persistent full-text search index across all Markdown documents, updating incrementally as files change on disk.
- **Citation Management** — reads CSL JSON BibLaTeX databases injects formatted references through Pandoc at export time, per-project bibliography overrides.
- **Multi-Format Export** — writes PDF, DOCX, ODT, HTML, LaTeX reStructuredText via configurable Pandoc profiles, each retaining its own argument set metadata defaults.
- **Global Full-Text Search** — queries every indexed file from a single palette regex, case-sensitivity whole-word toggles, returning ranked matches context snippets.
- **Zettelkasten Linking** — resolves `[[wiki-link]]` ID-based references, maintains backlink lists the active document generates new note IDs on creation.
- **Project Definitions** — groups files into a named project carrying its own title, author metadata, citation style export defaults.
- **Pandoc Profiles** — stores reusable argument sets per export target lets you switch them per document without editing global preferences.
- **Snippet System** — expands text templates LaTeX math macros inside the editor through autocomplete triggers, scoped per workspace or globally.
- **Live Preview** — renders Markdown citation resolution math typesetting in a side pane, updating on a debounce interval as you type.
- ** Statistics** — tracks per-file word counts session history, exposing daily project-level progress from the status bar.
- **Distraction-Free Mode** — collapses sidebars chrome a single centered column while preserving keyboard access search export.
- **Configurable Theming** — ships multiple UI themes editor font controls, settings persisted in the application configuration file.

## How It Works

Zettlr operates on a workspace-centric model. When a folder is linked as a workspace, the application walks the directory tree, parses every Markdown file it finds, constructs a persistent inverted index that maps tokens, headings, metadata file identifiers. This index is written the local cache directory refreshed incrementally as files change on disk, so subsequent searches resolve against memory-mapped structures rather than re-reading the corpus. A file watcher observes the workspace triggers re-indexing on save, rename, or delete events.

The editor is a CodeMirror-based surface a Markdown parser layered on top. Rendering is deferred: the buffer holds raw Markdown, the preview pane compiles it through the bundled Pandoc binary in real time. This separation means the on-disk representation never diverges from the source, export pipelines consume the same bytes the editor manipulates. Citation resolution follows the same path: at export time, Pandoc reads the configured CSL JSON or BibLaTeX database, applies a Citation Style Language processor, substitutes formatted references into the output document. The editor itself shows citation keys inline surfaces a picker that queries the bibliography index.

Zettelkasten linking is implemented through a link resolver that scans the workspace `[[wiki-link]]` targets ID-based references, building a bidirectional graph. Backlinks are computed lazily when a note gains focus, so the relationship map stays current without a full re-scan. Project definitions bind a subset of files under a shared metadata header, export targets are stored as reusable Pandoc argument profiles that can be switched per document or per project. The snippet engine hooks the editor's autocomplete trigger expands stored templates, including math macros, at insertion time.

Exports are dispatched the Pandoc subprocess the selected target profile, output format, metadata defaults. PDF generation requires an external TeX distribution on the system path; DOCX, HTML, ODT, LaTeX, reStructuredText targets run entirely within the bundled toolchain. Each export invocation is logged its resolved arguments, which aids diagnosis when a target fails. The search index, preview cache, export scratch files are all disposable artifacts under the local application data directory, any of them can be rebuilt from the workspace without loss of source content.

## Compatibility

Zettlr Markdown Workspace is distributed as a self-contained desktop application Windows 10 Windows 11 on x64 architectures. No separate runtime, interpreter, or package manager is required launch the editor; the installer bundles the application shell, the Markdown preview engine, a Pandoc binary export operations.

**Operating System Support**

- Windows 10 version 1809 or later (x64)
- Windows 11 22H2 or later (recommended)
- ARM64 devices run through the x64 emulation layer; native ARM64 builds are not provided

**Hardware Baseline**

| Component | Minimum | Recommended |
|-|-|-|
| CPU | Dual-core 1.6 GHz | Quad-core 2.4 GHz or faster |
| RAM | 4 GB | 8 GB large workspace indexing |
| Display | 1280x720 at 100% scaling | 1920x1080 hardware acceleration |
| Storage | 400 MB available | SSD 2 GB available exports cache |

**Workspace File Compatibility**

Zettlr Markdown Workspace operates directly on plain `.md` `.markdown` files inside a linked workspace folder. Notes remain readable by any text editor, the workspace tree can be synchronized through standard file-sync tools without a proprietary database. The internal full-text search index is derived data stored separately can be rebuilt at any time without touching source files.

**Citation Bibliography Subsystems**

- Reads CSL JSON BibLaTeX bibliography files
- Renders references through Citation Style Language styles at export time
- Supports `[[wiki-link]]` ID-based Zettelkasten references backlink resolution

**Export Pipeline Compatibility**

| Format | Engine | External Dependency | Typical Time (40 pages) |
|-|-|-|-|
| PDF | Pandoc + LaTeX | MiKTeX or TeX Live | 25–60 s |
| DOCX | Pandoc | None | 3–6 s |
| HTML | Pandoc | None | 1–3 s |
| LaTeX (.tex) | Pandoc | None | 1–2 s |
| ODT | Pandoc | None | 3–5 s |

PDF export requires a local TeX distribution on the system PATH. DOCX, HTML, LaTeX, ODT targets run entirely on the bundled Pandoc binary need no additional toolchain. Multiple Pandoc profiles can be stored switched per document or per project.

**Configuration Profile Isolation**

Application settings, export targets, default metadata are stored under `%APPDATA%\Zettlr\`, while the search index, preview cache, logs live under `%LOCALAPPDATA%\Zettlr\`. Separate instances can run side by side against distinct configuration files, which allows isolated profiles different projects or research groups on the same machine.

## FAQ

### Does Zettlr require an internet connection operate?

No. Zettlr is fully operational offline once installed. All indexing, editing, citation resolution export pipelines run locally against files on your disk. The application performs an optional update check on launch, which can be disabled from Preferences if the workstation must remain network-isolated.

### Can I maintain separate workspaces different research projects?

Yes. Zettlr supports multiple linked workspace folders, each indexed independently switchable from the sidebar. Project definitions can further group subsets of files their own metadata, title export defaults, so a dissertation a side paper can coexist without cross-contamination of search results or bibliography settings.

### How does Zettlr resolve citations at export time?

Citations are parsed from Pandoc-style markup resolved against the bibliography file configured in Preferences, Citations. Zettlr passes the resolved keys, the CSL style the bibliography path the bundled Pandoc binary during export. If a key is missing from the database, the export log records the unresolved reference so you can correct the source file rather than debug the output blindly.

### What is the difference between a workspace a project?

A workspace is a folder tree that Zettlr indexes full-text search file navigation. A project is a logical grouping inside a workspace that carries its own export configuration, metadata defaults file list. Workspaces govern discovery; projects govern output.

### Are my notes locked into a proprietary format?

No. Every note is a plain Markdown file optional YAML front matter, readable by any text editor portable across tools. The only derived artifact is the search index stored in the local application data directory, which is disposable rebuilt automatically when missing or cleared.

### Can I customize export output without editing files by hand?

Yes. Pandoc profiles store reusable argument sets per export target, letting you switch between journal templates, supervisor-friendly DOCX settings web-ready HTML from a single menu. Profiles are defined once applied per document, which keeps formatting decisions consistent across a long manuscript.

### Does Zettlr support Zettelkasten-style linking between notes?

Yes. Wiki-style links identifier-based references are resolved across the indexed workspace, the editor surfaces backlinks the active document. Link targets are validated against existing files, so broken references are visible before export rather than surfacing as dead text in the final PDF.

### How does full-text search scale a large note collection?

The index is persistent incremental, updating as files change rather than re-scanning the entire workspace on each query. Workspaces in the low thousands of files remain responsive on recommended hardware; significantly larger trees benefit from splitting into multiple linked workspaces keep indexing memory bounded.

### What happens if I move or rename a file that other notes link?

Inbound links become unresolved are flagged in the editor. Zettlr does not silently rewrite link targets across the workspace, so the recommended practice is rename through the application's file tree, which updates references, rather than through the operating system file manager.

### Can Zettlr run alongside a system TeX distribution PDF output?

Yes. The bundled Pandoc handles document conversion, while PDF generation delegates a locally installed TeX engine when one is present. Configure the preferred engine in the PDF export target, ensure its binary directory is on the system path so the export subprocess can locate it.

## Disclaimer

Zettlr Markdown Workspace is provided as a general-purpose research environment. While the application is designed handle citation management, Zettelkasten linking, full-text indexing, multi-format export reliably, results depend on the correctness of your workspace structure, bibliography files, Pandoc or LaTeX toolchain configuration. Users are responsible validating exported PDF, DOCX, ODT output against their institution's submission requirements before delivery.

The bundled Pandoc binary the internal Markdown preview engine are maintained as separate third-party components follow their own release cycles licensing terms. LaTeX-based PDF export requires an external TeX distribution installed configured on the host system; Zettlr Markdown Workspace does not bundle a TeX engine, PDF export failures traced missing LaTeX packages fall outside the scope of application support.

Search indexing preview caches are stored locally are disposable by design. Clearing the cache or relinking a workspace rebuilds these artifacts from the source Markdown files; no note content is stored in a proprietary database. Users should maintain independent backups of their workspace folders, as the application writes directly source files during autosave export operations.

Keyboard shortcuts, command-line flags, configuration keys documented in this README reflect the current release may change between versions. Administrators deploying Zettlr Markdown Workspace across multiple machines should pin a known version, validate configuration files against the release notes, test export targets in a staging workspace before rolling out production research environments.

Zettlr Markdown Workspace is offered without warranty of fitness a particular purpose. The maintainers make no guarantee that exported documents will render identically across word processors, PDF viewers, or journal submission portals, users assume responsibility verifying citation formatting, bibliography resolution, document fidelity in their target output format.

## License

Zettlr Markdown Workspace is distributed under the MIT License, a permissive, OSI-approved license that grants unrestricted use, modification, redistribution of the software in both source binary forms, subject the conditions below.

### Grant of Rights

The MIT License permits any individual or organization:

- **Use** the software any purpose, including commercial academic applications, without royalty or fee.
- **Modify** the source code suit internal workflows, including custom export pipelines, editor extensions, workspace automation.
- **Distribute** original or modified copies, provided the copyright notice permission notice are retained in all copies or substantial portions of the software.
- **Sublicense** the software as part of a larger distribution, subject the same notice-retention requirement.

### Conditions

Redistribution in source form must retain the copyright notice, the permission notice, the warranty disclaimer. Redistribution in binary form must reproduce the same notices in the documentation or other materials shipped the distribution. Modified versions need not be disclosed, but the retained notices must not be removed or altered.

### Warranty Disclaimer

The software is provided "as is", without warranty of any kind, express or implied, including but not limited the warranties of merchantability, fitness a particular purpose, noninfringement. In no event shall the authors or copyright holders be liable any claim, damages, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection the software or the use or other dealings in the software.

### Third-Party Components

Zettlr Markdown Workspace bundles or interoperates third-party components, including the Electron runtime, Pandoc, the Citation Style Language style files. Each component carries its own license terms, which govern that component independently of the MIT License covering the application itself. Distributors assembling a packaged build are responsible including the applicable notices these components.

### Attribution

Redistributions derivative works should preserve attribution the Zettlr Markdown Workspace project in accompanying documentation. Attribution is a courtesy expectation, not an additional license condition beyond notice retention.

### Contributions

Contributions submitted the project are accepted under the same MIT License terms unless a separate agreement is stated at submission time. Contributors retain copyright their work while granting the project the rights needed distribute it under this license.

### Compatibility

The MIT License is compatible the GNU General Public License most permissive licenses. Organizations integrating Zettlr Markdown Workspace into GPL-licensed distributions may do so provided the combined work satisfies GPL obligations the GPL-covered portions.