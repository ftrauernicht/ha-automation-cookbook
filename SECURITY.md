# Sicherheit

## Eine Lücke melden

Bitte **nicht als öffentliches Issue.** Nutzen Sie bei GitHub die private
Meldung: *Security → Report a vulnerability*. Die Funktion ist für dieses
Repository eingeschaltet; was Sie dort schreiben, sieht nur ich.

Dies ist eine Sammlung einzelner Muster zum Übernehmen, kein Produkt mit
Bereitschaftsdienst. Eine Antwort kann ein paar Tage dauern. Ein Dankeschön
gibt es trotzdem.

## Welche Stände gepflegt werden

Nur `main` und das jeweils neueste Release.

## Angriffsfläche

Hier läuft nichts, es lauscht nichts, und es gibt keine Zugangsdaten. Jedes
Muster unter [`patterns/`](patterns/) steht für sich und wird von jemandem in
seine **eigene** Home-Assistant-Konfiguration übernommen; dort läuft es dann
mit allem, was Home Assistant darf.

Daraus folgt für Meldungen:

- **Ein Muster, das gefährlicher ist, als es aussieht, ist eine echte
  Meldung.** Etwa eine Vorlage, die Werte ungeprüft in ein `shell_command`
  oder in eine Template-Auswertung gibt, oder eine, die mehr Entitäten
  anfasst, als ihre Beschreibung behauptet. Solche Muster werden abgeschrieben
  und landen in fremden Anlagen.
- **Es wird nichts aus dem Netz nachgeladen.** Kein Muster holt sich Daten von
  einer fremden Adresse.
- **Dass ein Muster bei Ihnen nicht funktioniert, ist keine
  Sicherheitsmeldung.** Dafür gibt es Issues, und sie sind willkommen.

## Was dafür getan ist

| Maßnahme | Wo |
|---|---|
| Alle Muster werden geprüft, nicht nur abgelegt | `.github/workflows/validate.yml`, `scripts/` |
| Jedes Muster steht für sich; keines hängt von einem anderen ab | `patterns/` |
| Abhängigkeiten der Workflows: Dependabot wöchentlich | `.github/dependabot.yml` |
| Dependabot-Sicherheitswarnungen und private Meldung | Repository-Einstellungen |
