# Wonderbrass – Website

[![Build & Deploy nach GitHub Pages](https://github.com/wonderbrass/wonderbrass-blechsound.de/actions/workflows/pages.yml/badge.svg)](https://github.com/wonderbrass/wonderbrass-blechsound.de/actions/workflows/pages.yml)

Quellcode der offiziellen Website von [Wonderbrass](https://wonderbrass-blechsound.de/) – Blechbläser-Combo mit Terminen, Bandmitgliedern, Sponsoren und Impressum.

## Tech-Stack

- [Jekyll](https://jekyllrb.com) 4.3 (Ruby, statischer Seitengenerator)
- [Bootstrap](https://getbootstrap.com) 5 und [Font Awesome](https://fontawesome.com) 6 (Icons) als Ruby-Gems eingebunden (siehe [_plugins/](_plugins)), keine vendorten CSS-Dateien und kein CDN-Aufruf zu Drittanbietern
- Bootstraps JS-Bundle (`assets/js/vendor/bootstrap.bundle.min.js`, manuell vendort passend zur Gem-Version) nur für die Collapse-Funktion des mobilen Navigations-Togglers – sonst kein eigenes JavaScript

### Farben

| Rolle       | Hex       | Verwendung                          |
|-------------|-----------|--------------------------------------|
| Primär      | `#B0892D` | Buttons, Akzente, Überschriften-Linie |
| Sekundär    | `#252525` | Fließtext, Navigation, Footer         |
| Tertiär     | `#C4C4C4` | Trennlinien, dezente Flächen          |

Definiert in `_sass/_variables.scss` – dort auch die Bootstrap-Farb-Map
(`$theme-colors`), damit z.&nbsp;B. `btn-primary` automatisch in Gold erscheint.

## Lokale Entwicklung

Voraussetzung: Ruby >= 3.1 und Bundler.

```bash
bundle install             # Gems installieren
bundle exec jekyll serve   # Dev-Server mit Live-Rebuild unter http://127.0.0.1:4000/
bundle exec jekyll build   # Statische Seite nach _site/ bauen
bundle exec rake           # Testsuite
```

Die Tests in `test/` (minitest) prüfen das Konzertmeister-Skript, die Daten in `_data/` und die gebaute Seite:
Links, Bilder und Skripte über [html-proofer](https://github.com/gjtorikian/html-proofer), die Terminseite mit
Beispielterminen aus `test/fixtures/` und die Seiten, die aus den Daten entstehen. Sie bauen die Seite in einen
temporären Ordner und brauchen weder Netz noch API-Schlüssel. Der Workflow
[`test.yml`](.forgejo/workflows/test.yml) führt sie bei jedem Pull Request und jedem Push auf `develop` aus.
Einen Linter gibt es nicht.

## Struktur

- `index.html`, `ueber-uns.html`, `termine.html`, `sponsoren.html`, `impressum.html` – die Seiten der Website
- `_layouts/`, `_includes/` – gemeinsames Seitengerüst (Header, Footer, Sponsor-Karte)
- `_data/` – listenartiger Inhalt (Bandmitglieder, Anlässe, Sponsoren, Termine), wird per `{% for %}`-Schleife eingebunden
- `_sass/`, `assets/css/main.scss` – Styling (Bootstrap + eigene Anpassungen)
- `_config.yml` – Site-Einstellungen inkl. Bandkontakt (`contact.*`) und Theme-Color
- `script/fetch_termine.rb` – holt die Konzerttermine von der Konzertmeister-API (siehe unten)
- `test/`, `Rakefile` – Testsuite (`bundle exec rake`)

Mehr Architektur-Details (inkl. einiger nicht offensichtlicher Stolperfallen) stehen in [CLAUDE.md](CLAUDE.md).

## Konzertmeister-API (Termine)

Die Termine werden nicht manuell gepflegt, sondern bei jedem Build von
[Konzertmeister](https://konzertmeister.app) über `script/fetch_termine.rb`
abgerufen. Übernommen werden nur Termine vom Typ *Performance*, mit Status
*aktiv* und die von der Band explizit für die öffentliche Website
freigegeben wurden (`publicsite: true` in Konzertmeister). Das Script
schreibt zwei Dateien:

- `_data/termine.yml` – alle kommenden Termine.
- `_data/termine_vergangen.yml` – bereits stattgefundene Termine des
  laufenden Kalenderjahres (ab 1. Januar), neueste zuerst.

**API-Key erstellen:** In der [Konzertmeister-Web-App](https://web.konzertmeister.app)
unter den Organisationseinstellungen einen API-Key für die M2M-Schnittstelle
anlegen.

**API-Key sicher hinterlegen:** Ein Konzertmeister-API-Key darf **niemals**
im Repository landen (GitHub Pages ist immer öffentlich erreichbar, egal ob
das Repo privat oder öffentlich ist). Stattdessen als **verschlüsseltes
Repository-Secret** hinterlegen:

Settings → Secrets and variables → Actions → *New repository secret* →
Name `KONZERTMEISTER_API_KEY`, Wert der API-Key.

Der Workflow ([`.github/workflows/pages.yml`](.github/workflows/pages.yml))
reicht das Secret nur während des Build-Jobs als Umgebungsvariable an das
Fetch-Script durch – der Key landet nie im ausgelieferten `_site`-Verzeichnis
und ist für Website-Besucher:innen nicht einsehbar.

**Lokal mit echten Daten arbeiten** (optional): Key nur für den einen
Aufruf als Umgebungsvariable setzen, nicht dauerhaft exportieren:

```bash
KONZERTMEISTER_API_KEY="dein-key" bundle exec ruby script/fetch_termine.rb
```

Wer den Key dauerhaft lokal ablegen will: `.env.example` nach `.env.local`
kopieren und den Key eintragen (gitignored, Secrets nie in `.env`). Geladen
wird die Datei nur für den einen Aufruf, die Klammern halten die Variable aus
der übrigen Shell heraus:

```bash
(set -a; . ./.env.local; bundle exec ruby script/fetch_termine.rb)
```

Ohne gesetzten Key bleiben die zuletzt im Repo vorhandenen
`_data/termine*.yml` unverändert – lokales Entwickeln funktioniert also auch
ohne Key.

## Heartbeat

GitHub schaltet geplante Workflows nach 60 Tagen ohne Aktivität im Repo ab, damit auch den täglichen Deploy. [`.forgejo/workflows/heartbeat.yml`](.forgejo/workflows/heartbeat.yml) committet deshalb am 1. jedes Monats nach `main`. `main` ist geschützt, und der automatische Forgejo-Token kann dort nicht pushen. Der Workflow nutzt deshalb den Token eines Bot-Benutzers.

**Einrichten:**

1. In Forgejo einen eigenen Bot-Benutzer anlegen und ihm in diesem Repo Schreibrechte geben, sonst nirgends.
2. Settings → Branches → Regel für `main`: Push nur für die Whitelist erlauben und dort nur den Bot-Benutzer eintragen.
3. Token mit dem Recht `write:repository` erstellen und in 1Password ablegen. Der Bot kann sich nicht anmelden (Passwort-Login ist aus), deshalb erzeugt ihn ein Admin im Forgejo-Container: `forgejo admin user generate-access-token --username <bot> --token-name <name> --scopes write:repository --raw`. Der Name muss je Benutzer eindeutig sein.
4. Den Token im Repo unter Settings → Actions → Secrets als `HEARTBEAT_TOKEN` eintragen.

**Rotieren:** neuen Token wie in Schritt 3 erstellen, Secret `HEARTBEAT_TOKEN` überschreiben, den Workflow `heartbeat` unter Actions von Hand starten. Erst wenn er grün ist, den alten Token löschen (die CLI kann das nicht, die Zeile in der Tabelle `access_token` der Forgejo-Datenbank über ihre `id` entfernen). Schlägt der Lauf fehl, den alten Wert aus 1Password wieder eintragen.

## Deployment

Die Website liegt auf [GitHub Pages](https://pages.github.com) unter der eigenen Domain `https://wonderbrass-blechsound.de` (Datei `CNAME`, deshalb `baseurl: ""` in `_config.yml`).

Das Repo liegt in Forgejo und wird per Push-Mirror nach GitHub gespiegelt. Alle Änderungen laufen über den `develop`-Branch. Sobald `develop` nach `main` gemergt wird, laufen automatisch zwei Workflows:

- [`.github/workflows/pages.yml`](.github/workflows/pages.yml) (GitHub Actions) baut die Seite und deployed sie auf GitHub Pages. GitHub Pages' eigener Safe-Mode-Build erlaubt keine zusätzlichen Gems wie `bootstrap`/`font-awesome-sass` oder eigene `_plugins` – deshalb baut der Workflow die Seite selbst per `bundle exec jekyll build`. Er läuft zusätzlich täglich per `schedule`, damit neue/geänderte Konzertmeister-Termine auch ohne Code-Änderung erscheinen.
- [`.forgejo/workflows/release.yml`](.forgejo/workflows/release.yml) (Forgejo Actions) erstellt Tag und Forgejo-Release nach dem Schema `YYYY.MM.N` (z.&nbsp;B. `2026.08.1`). Der Tag wird per Push-Mirror nach GitHub gespiegelt.

**Einmalig im Repository einrichten:** Settings → Pages → *Build and deployment* → Source auf **„GitHub Actions"** stellen.
