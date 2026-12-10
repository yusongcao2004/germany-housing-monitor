# Germany Housing Monitor

[English](README.md) · [简体中文](README.zh-CN.md) · Deutsch

Ein lokaler Monitor für die Wohnungssuche in Deutschland, bei dem Datenschutz an erster Stelle steht. Er durchsucht konfigurierte ImmoScout-Suchseiten, kann authentifizierte Suchauftrag-Benachrichtigungen ausgewählter Plattformen einlesen, dedupliziert Inserate in SQLite und stellt Benachrichtigungen per Telegram oder E-Mail in eine Warteschlange. Ein optionaler Kontakt-Workflow erstellt unveränderliche Entwürfe, hält aber jeden Kontakt zu Vermietern hinter einer Prüfung und Freigabe pro Inserat.

## Was standardmäßig sicher ist

- Telegram, E-Mail, das Einlesen offizieller Mails, Personalisierung per Modell und das Entwerfen von Kontaktanfragen sind in der Beispielkonfiguration deaktiviert.
- Ein echter Versandweg zu Vermietern ist nicht enthalten. Der mitgelieferte Kontakt-Transport ist synthetisch und kann keine Nachricht an eine Wohnungsplattform senden.
- Bewerberprofile, Zugangsdaten, Browser-Cookies, Logs, Backups und SQLite-Dateien sind von Git ausgeschlossen.
- Offiziellen Suchauftrag-Mails wird nur vertraut, wenn Absenderdomain, Gmail-DMARC-Authentifizierung, Plattformidentität und die Plattform des Inseratslinks übereinstimmen.
- Inseratstexte und Antworten von Vermietern sind nicht vertrauenswürdige Daten. Sie werden angezeigt oder zusammengefasst, aber nie als Anweisungen ausgeführt.
- Browser-Debugging läuft nur über Loopback, und ein bereits vorhandener Debugging-Endpunkt wird abgelehnt statt wiederverwendet.

## Aktueller Umfang

| Funktion | Status |
| --- | --- |
| Erkennung von ImmoScout-Ergebnissen | Implementiert über eine eigene Chrome-Sitzung |
| Suchauftrag-Mails von WG-Gesucht / Immowelt | Implementiert, deaktiviert, bis die Filter verifiziert sind |
| Plattformübergreifende Identität und Snapshot-Verlauf | Implementiert |
| Benachrichtigungen per Telegram und E-Mail | Implementiert, standardmäßig deaktiviert |
| Kontaktentwürfe mit Freigabepflicht | Implementiert, standardmäßig deaktiviert |
| Echte Übermittlung an Vermieter | Nicht enthalten |
| Einlesen von Kleinanzeigen | Fail-closed / nicht integriert |

Strukturen von Suchseiten und Plattformregeln können sich ändern. Einen Anbieter vor der Nutzung erneut verifizieren und dessen Nutzungsbedingungen und Rate Limits beachten.

## Voraussetzungen

- Python 3.11 oder neuer
- Node.js mit npm
- Google Chrome for Testing oder eine kompatible ausführbare Datei, ausgewählt über `HOUSING_MONITOR_CHROME_PATH`
- macOS für die Integration von Apple Mail und launchd; der Code für SMTP-Benachrichtigungen ist ansonsten plattformunabhängig

Die Python-Laufzeit nutzt nur die Standardbibliothek. Die Browser-CLI wird lokal aus `package.json` installiert.

## Schnellstart

```bash
git clone YOUR_REPOSITORY_URL
cd germany-housing-monitor
npm install
cp examples/config.example.json config.json
mkdir -p state
cp examples/contact_profile.example.json state/contact_profile.json
cp .env.example .env
python3 -m unittest discover -v
python3 scripts/preflight.py
python3 housing_workflow.py simulate
```

`config.json` und `state/contact_profile.json` lokal bearbeiten. Beide werden von Git ignoriert. Das Beispielprofil verwendet fiktive Personen und darf nicht für eine echte Bewerbung genutzt werden.

Vor dem ersten echten Suchlauf eine stille Baseline anlegen, damit bestehende Inserate nicht die Benachrichtigungen überfluten:

```bash
python3 monitor.py --baseline-only --no-jitter
```

Einen normalen Suchzyklus explizit ausführen:

```bash
python3 monitor.py --run-once
```

`python3 monitor.py` ohne Operation gibt nur die Verwendung aus und beendet sich; es öffnet nie den Browser und durchsucht keine Inserate.

Wenn das Nachhol-Scannen aktiviert ist, dessen tiefere Grenze einmal initialisieren:

```bash
python3 monitor.py --initialize-catch-up-baseline
```

## Konfiguration

Wichtige Überschreibungen per Umgebungsvariable:

| Variable | Zweck |
| --- | --- |
| `HOUSING_MONITOR_CONFIG` | Pfad zur privaten Laufzeitkonfiguration |
| `HOUSING_MONITOR_STATE_DIR` | SQLite, Outbox, Logs und Locks |
| `HOUSING_MONITOR_BROWSER_PROFILE_DIR` | Eigenes Browserprofil |
| `HOUSING_MONITOR_CONTACT_PROFILE` | Privates Bewerberprofil |
| `HOUSING_MONITOR_ENV_FILE` | Ignorierte dotenv-Datei |
| `HOUSING_MONITOR_CHROME_PATH` | Ausführbare Chrome-Datei |
| `AGENT_BROWSER_PATH` | Überschreibung der ausführbaren Datei von `agent-browser` |

Telegram-Zugangsdaten können als `TELEGRAM_BOT_TOKEN` und `TELEGRAM_CHAT_ID` in der Prozessumgebung oder in der ignorierten `.env` angegeben werden. Die optionale Personalisierung über DeepSeek nutzt `DEEPSEEK_API_KEY`, `DEEPSEEK_MODEL` und `DEEPSEEK_BASE_URL`. Öffentliche Inseratstexte dürfen nur dann an dieses Modell gesendet werden, wenn die Personalisierung ausdrücklich aktiviert ist; Bewerberdaten sind nicht enthalten.

E-Mail unterstützt ein vorhandenes Apple-Mail-OAuth-Konto oder SMTP mit einem App-Passwort, das im macOS-Schlüsselbund gespeichert ist. Mail-Passwörter nicht in JSON oder `.env` ablegen.

## Sicherheitsmodell für Kontakte

Der Workflow trennt Erkennung, Entwurf, Freigabe und Zustellung:

1. Ein Inserat muss den groben Zimmerfilter und den verifizierten Warmmietenfilter bestehen.
2. Ein lokaler Entwurf wird gehasht und als unveränderliche Revision gespeichert.
3. Die bedienende Person muss die konfigurierten Anforderungen an Grundriss, Einzugstermin, Pendelweg, Einrichtungen in der Nähe und Gesamtmiete prüfen.
4. Die Freigabe bindet Inserats-ID, Entwurfs-Hash, Nachweise, Freigabenachricht, freigebende Person und Ablaufzeit.
5. Eine Revision widerruft frühere Freigaben.
6. Bei unklarem Zustellergebnis wird eingefroren, statt automatisch neu zu versuchen.

Auch wenn die Konfiguration auf Live-Modus umgestellt wird, hat dieses Repository keinen echten Transport zu einem Anbieter. Einen hinzuzufügen erfordert ein separates Security Review und einen Abnahmetest.

## launchd

Die eingecheckten plist-Dateien enthalten nur Platzhalter. Lokale Kopien rendern, ohne die Vorlagen zu bearbeiten:

```bash
python3 scripts/render_launchd.py \
  --python "$(command -v python3)" \
  --project-dir "$PWD"
```

Die erzeugten `.local.plist`-Dateien vor dem Laden prüfen. Der Renderer ruft nie `launchctl` auf.

## Verifikation

```bash
python3 -m compileall -q .
python3 -m unittest discover -v
python3 scripts/preflight.py
```

Der Datenschutz-Preflight schlägt fehl bei privaten Laufzeitverzeichnissen, lokaler Konfiguration, persönlichen E-Mail-Adressen, macOS-Benutzerpfaden, gängigen Secret-Formaten, Datenbanken, Logs, großen Dateien und unerwarteten Binärdateien. Adressen unter reservierten Beispieldomains und ausdrücklich freigegebenen Service-Domains von Wohnungsplattformen bleiben in Tests erlaubt.

## Repository-Richtlinie

Den Datenschutz-Preflight unmittelbar vor jedem öffentlichen Push ausführen. Niemals `state/`, `browser-profile/`, `backups/`, `.env`, `config.json`, exportierte E-Mails, Screenshots authentifizierter Seiten oder Bewerbungsunterlagen committen.

Lizenziert unter der MIT License. Siehe [LICENSE](LICENSE).
