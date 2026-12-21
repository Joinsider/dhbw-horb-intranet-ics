# ADR 0009: Schalter zum Pausieren des Intranet-Abrufs

- Status: akzeptiert
- Datum: 2026-12-21

## Kontext

Bei Wartungsarbeiten an Dualis/Intranet soll der Container nichts mehr abfragen (keine Requests, keine Login-Versuche, siehe ADR 0006), aber weiter den gespeicherten Stand als ICS ausliefern. Der Schalter soll dort geändert werden, wo auch die übrige Konfiguration steht (Env-Variablen im Compose-Service), nicht über die URL.

## Entscheidung

- Env-Variable `SYNC_ENABLED` (Standard `true`). Akzeptiert werden `true/false`, `1/0`, `yes/no`, `on/off` ohne Beachtung der Groß-/Kleinschreibung. Ein anderer Wert lässt den Start abbrechen, damit ein Tippfehler den Abruf nicht unbemerkt an- oder abschaltet.
- Bei `false` kehrt `ScheduleService.refresh()` als Erstes zurück, auch bei `?cache=false`. Es gibt keinen Request und keinen Login-Versuch. Der Zeitstempel des letzten Abrufs und die Login-Sperre bleiben unberührt.
- `/calendar.ics` liefert den gespeicherten Stand mit `200` und dem Header `X-Sync-Paused: true`. `X-Refresh-Failed` bleibt `false`, weil nichts fehlgeschlagen ist.

## Verworfene Alternativen

- Endpunkt `POST /sync` mit Zustand in der Datenbank: wirkt ohne Neustart, wird aber über die URL bedient. Gewünscht ist die Konfiguration per Env-Variable.
- Flag-Datei im Volume: bräuchte Zugriff auf das Volume.

## Konsequenzen

- Eine Änderung braucht einen Neustart bzw. Redeploy des Containers. Die Datenbank im Volume bleibt erhalten.
- Nach dem Fortsetzen holt der nächste Kalender-Abruf alle abgelaufenen Wochen nach (Cache-TTL, Mindestpause wie gewohnt).
- Während der Pause werden Änderungen im Intranet nicht übernommen. Wochen, die in dieser Zeit neu in den Zielzeitraum rücken, fehlen bis zum Fortsetzen.
