# Changelog

## 0.1.3

### Internal

- **Shared release tasks.** `changelog`, `release` and a new `unreleased` (what is waiting to be released; exit 1 when nothing is) come from radiosilence/repo-tools at a pinned commit, in place of copies that had drifted.
- **Shared tasks from repo-tools' main.** `changelog`, `unreleased`, `release`, `fmt`, `audit` and `setup:hooks` come from radiosilence/repo-tools as a whole directory, so new shared tasks arrive without a change here; a task of the same name here still wins.
- **README pin moved by the shared release.** The `release:bump` hook that kept the README's dependency line in step is gone; the shared release does it.
- **Dependencies are updated.** Every crate moves to its newest compatible release that is at least three days old.
- **Pull requests skip the audit and builds.** Pull requests run formatting, lint and tests; the security audit, the MSRV check and the packaging dry run run on `main`.
- **Git hooks shared from repo-tools.** `hk.pkl` replaces `lefthook.yml` and amends the hooks every Rust repository uses, so a fix to them reaches this one without a pull request. Commits now set unstaged changes aside while formatting, and check staged workflows and scripts with actionlint and shellcheck. Run `mise run setup:hooks` to install them.
- **Lint passes on Rust 1.101.** `message.rs` keeps its tests last, as clippy now asks.
- **Renovate alone updates dependencies.** Dependabot opened the same updates beside it.
- **Only `main` can publish to crates.io.** The publish job runs in a GitHub environment that no other branch may use.

## 0.1.2

### Internal

- **Cargo dependencies updated.** `cargo update` moves 2 crate(s) to their newest releases: `memchr`, `serde_json`.

## 0.1.1

### Fixed

- **`Catalogs` is `Send` and `Sync`.** The crate enables ICU4X's `sync` feature itself, so a server can share its catalogues between threads without another dependency happening to enable it.

### Internal

- **Cargo dependencies updated.** `cargo update` moves 1 crate(s) to their newest releases: `rustc-hash`.

## 0.1.0

The first release, extracted from [blit](https://github.com/radiosilence/blit), where it translates the site into 36 locales.

### Added

- **The gettext vocabulary in Askama templates.** `__`, `__p`, `__n` and `__np` resolve to methods once a template implements `Translate`. The English is the msgid, so an untranslated string renders in the source language. `%{name}` placeholders are filled by name, and the `h` variants carry markup whose tags code registers and everything else is escaped.
- **Extraction with Askama's own parser, and merging into `.po` files.** A call whose English is not a string literal fails extraction with its line. Merging keeps translations, comments, flags and header metadata, moves a reworded message's translation to its new id as fuzzy, and names every message it deletes.
- **Plural forms from CLDR.** `icu_plurals` picks the `msgstr[n]` for a count. A catalogue whose `Plural-Forms` header disagrees with CLDR, in the number of forms or the form any count selects, fails to load.
