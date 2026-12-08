# Kubus

Parametrisches CAD für den 3D-Druck, gemacht für die Arbeit mit **Claude**: Claude beschreibt die Teile als
Datei, Kubus rechnet sie, prüft sie und exportiert STL für den Drucker. Man kann die Teile auch selbst im
Programm ansehen, Maße ändern, Baugruppen bewegen (Mutter auf der Schraube drehen, Zahnräder drehen) und
einzeln als STL exportieren.

Dieses Repository enthält nur die fertigen **Setups** und die Versionshinweise.

## Herunterladen und installieren

> **Aktuelle Version: 0.31.4** – [**Kubus-Setup-0.31.4.exe herunterladen**](https://github.com/FigBudge/Kubus/releases/download/v0.31.4/Kubus-Setup-0.31.4.exe)
> · [Neuerungen](https://github.com/FigBudge/Kubus/releases/tag/v0.31.4) · [alle Versionen](https://github.com/FigBudge/Kubus/releases)

1. Das Setup über den Link oben herunterladen (oder unter
   **[Releases › neueste Version](https://github.com/FigBudge/Kubus/releases/latest)**).
2. Ausführen. Windows zeigt eventuell „Der Computer wurde durch Windows geschützt“, weil das Setup nicht
   signiert ist: **Weitere Informationen › Trotzdem ausführen**.
3. Das Setup braucht keine Administratorrechte. Es installiert Kubus für den aktuellen Benutzer und legt den
   Arbeitsordner **Dokumente\Kubus-Modelle** für Claude an.

### Setup wird blockiert, ohne „Trotzdem ausführen“, oder Fehler `0xc0e90002`?

Dann ist in Windows 11 die **Intelligente App-Steuerung** (Smart App Control) eingeschaltet. Sie lässt nur
signierte Programme zu, und das Kubus-Setup ist nicht signiert. Anders als beim Hinweis oben gibt es dann keinen
Knopf zum Weitermachen.

Manchmal zeigt Windows dabei nur eine Fehlermeldung mit dem Code **`0xc0e90002`**. Das ist kein Fehler in Kubus
und keine kaputte Datei: Der Code bedeutet, dass eine Windows-Sicherheitsrichtlinie die Datei absichtlich
gesperrt hat (`STATUS_SYSTEM_INTEGRITY_POLICY_VIOLATION`). Auf privaten Rechnern ist das fast immer die
Intelligente App-Steuerung. Auf Firmenrechnern kann auch eine Richtlinie der IT-Abteilung dahinterstecken; dann
hilft nur die IT.

Ausschalten lässt sie sich unter **Windows-Sicherheit › App- & Browsersteuerung › Einstellungen für intelligente
App-Steuerung › Aus**. Bitte vorher bedenken:

- Danach prüft Windows auch andere neue Programme nicht mehr auf diese Weise. Der normale Virenschutz
  (Microsoft Defender) und SmartScreen bleiben aktiv.
- Je nach Windows-Version lässt sich die Intelligente App-Steuerung danach **nicht einfach wieder
  einschalten**, sondern nur durch Zurücksetzen bzw. Neuinstallation von Windows.

Wer das nicht möchte, kann Kubus auf diesem Rechner derzeit leider nicht installieren.

Voraussetzung: Windows 10 oder 11 (64 Bit) mit OpenGL-fähiger Grafik.

## Updates

Kubus sucht beim Start automatisch nach einer neuen Version. Gibt es eine, zeigt es die Neuerungen; mit
**Jetzt installieren** lädt es das Setup, installiert es und startet neu. Von Hand: **Hilfe › Nach Updates suchen**.
Die eigenen Modelle und `CLAUDE.md` im Arbeitsordner bleiben bei Updates erhalten.

## Mit Claude arbeiten

1. Die Claude-App für Windows von [claude.ai/download](https://claude.ai/download) installieren und mit dem
   eigenen Konto anmelden.
2. Im Bereich **Code** den Ordner `Dokumente\Kubus-Modelle` öffnen. Claude liest dort `CLAUDE.md` und
   `KUBUS.md` und weiß damit, wie Kubus funktioniert.
3. Beschreiben, was gebaut werden soll – z. B. „Bau mir einen Handyhalter für den Schreibtisch, das Handy ist
   76 × 160 × 9 mm“. Claude zeigt eine drehbare Vorschau und eine Maßtabelle und exportiert auf Wunsch die STL.

Eigene Vorlieben (Drucker, Spiel für Passungen …) gehören in `CLAUDE.md` im Arbeitsordner.

## Im Programm

- Drehen: rechte Maustaste · Verschieben: mittlere Maustaste · Zoomen: Mausrad
- **M**: Maß-Modus – Maus über eine Fläche zeigt ihre Maße mit Namen, Doppelklick ändert sie. Die Namen
  (z. B. „Block.1.L30“) versteht auch Claude: „Block.1.L30 auf 80 mm“.
- Baugruppen (`.cadasm`): Teile mit der Maus ziehen bzw. über die Regler bewegen; Kubus prüft dabei das Spiel.
- **3D-Druck › Überhänge zeigen**, **Auf Fläche legen**, **STL exportieren**.
