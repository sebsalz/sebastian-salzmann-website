# sebastian-salzmann-website

Akademische Portfolio-Website, gebaut mit [Jekyll](https://jekyllrb.com/) und dem
[Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) Theme.

## Lokal testen

Voraussetzung: Ruby (empfohlen: über [rbenv](https://github.com/rbenv/rbenv) oder
[rvm](https://rvm.io/), auf dem Mac ggf. vorher `brew install ruby`).

```bash
bundle install
bundle exec jekyll serve
```

Die Seite ist danach unter <http://localhost:4000> erreichbar. Änderungen an
Markdown-Dateien werden automatisch neu gebaut.

## Inhalte anpassen

- `_config.yml` – Name, Bio, Social-Links, Titel der Seite
- `_data/navigation.yml` – Menüpunkte im Header
- `index.md` – Startseite
- `_pages/cv.md` – Lebenslauf
- `_pages/projects.md` – Projekte
- `_pages/contact.md` – Kontakt
- `assets/images/profile.jpg` – eigenes Profilbild hier ablegen (Pfad in `_config.yml` unter `author.avatar` anpassen, falls anderer Dateiname)

Alle Stellen, die noch ausgefüllt werden müssen, sind mit `TODO` oder
`[Platzhalter]` markiert.

## Veröffentlichen (GitHub Pages)

1. Repository auf GitHub anlegen und diesen Code pushen.
2. Unter **Settings → Pages** als Quelle **GitHub Actions** wählen (der
   mitgelieferte Workflow unter `.github/workflows/pages.yml` baut und
   deployed die Seite automatisch bei jedem Push auf `main`).
3. Optional: eigene Domain unter **Settings → Pages → Custom domain**
   eintragen und passende DNS-Einträge beim Domain-Registrar setzen.
