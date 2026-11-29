# Ingame Testing – PaTiDungeon

World of Warcraft: Forever
Interface: 16001

Diese Datei dokumentiert ausschließlich Tests im echten WoW-Client.

Automatisierte Tests, CI und Code Review zählen NICHT als Ingame-Verifikation.
Regeln und Eintragen von Ergebnissen: [PaTiAdmin/docs/TESTING.md](https://github.com/patpaskoch/PaTiAdmin/blob/main/docs/TESTING.md#in-game-test-files).

Scope: Instanz (Name, Typ) und selbst gezeichnete Karte pro Instanz. Gruppengröße, Kampfstatus und Gruppenleitung entfernt (2026-10-17). Keine Boss-, Loot- oder Dungeonquest-Funktionen.

## Legende

- [ ] offen / noch nicht bestätigt
- [x] vom Owner im echten Client bestätigt
- ❌ FAIL = im echten Client fehlgeschlagen
- 🔧 FIX IMPLEMENTED = Codefix vorhanden, Retest noch offen
- ✅ VERIFIED = erfolgreich im echten Client bestätigt
- MANUAL RETEST REQUIRED = erneuter Test notwendig

## Installation / Laden

- [ ] PT-DUNGEON-001 Fresh Install aus dem Release-ZIP: genau ein Ordner `PaTiDungeon/`, Addon lädt allein
- [ ] PT-DUNGEON-002 PaTiDungeon erscheint in der AddOn-Liste mit Beschreibung
- [x] PT-DUNGEON-003 Icon in der AddOn-Liste korrekt, keine weiße oder fehlende Textur
  - ✅ VERIFIED 2026-10-02
  - Owner: die Icons erscheinen im Spiel in der AddOn-Liste korrekt.
- [ ] PT-DUNGEON-004 Login ohne Lua-Fehler
- [ ] PT-DUNGEON-005 `/reload` ohne Lua-Fehler

## Fenster

- [ ] PT-DUNGEON-010 `/pd` bzw. `/patidungeon` blendet das Fenster ein und aus; `/pd show`, `/pd hide`
- [ ] PT-DUNGEON-011 Fenster am Header verschieben (entsperrt)
- [ ] PT-DUNGEON-012 Position bleibt nach `/reload`
- [ ] PT-DUNGEON-013 Lock/Unlock (••• und `/pd lock` / `unlock`): gesperrt nicht verschiebbar
- [ ] PT-DUNGEON-014 Größe (Scale) wirkt
- [ ] PT-DUNGEON-015 Einstellungen öffnen (`/pd settings` und •••) und speichern
- ~~PT-DUNGEON-016 Collapse/Expand über •••, Zustand bleibt nach `/reload`~~
  - RETIRED 2026-11-29 – Owner: Einklappen/Ausklappen nicht mehr im •••-Menü, nur über den Pfeil oben rechts (seit 2026-11-25); geprüft durch PT-SUITE-170
- [ ] PT-DUNGEON-017 Test Mode `/pd test` zeigt Beispieldaten
- [ ] PT-DUNGEON-018 Panel-Deckkraft 30–100 %: nur der Hintergrund ändert sich
- [ ] PT-DUNGEON-019 Keine Einrast-Einstellung mehr, Fenster frei verschiebbar
- [ ] PT-DUNGEON-020 `/pd reset` setzt die Position zurück

## SavedVariables

- [ ] PT-DUNGEON-030 Einstellungen bleiben nach `/reload`
- [ ] PT-DUNGEON-031 Einstellungen bleiben nach Relog
- [ ] PT-DUNGEON-032 Update mit alten Einstellungen: Position und Werte bleiben
- [ ] PT-DUNGEON-033 „Standard wiederherstellen“ setzt die Einstellungen zurück

## Sprachen

- [ ] PT-DUNGEON-040 deDE: alle Texte deutsch
- [ ] PT-DUNGEON-041 Sprache enUS in den Einstellungen: nach `/reload` englisch
- [ ] PT-DUNGEON-042 zhCN/zhTW/koKR: Englisch als Rückfall, keine Schlüsselnamen oder Kästchen
- [ ] PT-DUNGEON-043 Keine abgeschnittenen wichtigen Texte (deDE), lange Instanznamen

## Instanz

- [x] PT-DUNGEON-050 Außerhalb einer Instanz: richtige Anzeige (keine Instanz)
  - ✅ VERIFIED 2026-10-18
  - Owner: in der Abhak-Liste als „Geht“ markiert
- [x] PT-DUNGEON-051 Dungeon betreten: Name und Typ „Dungeon“ erscheinen
  - ✅ VERIFIED 2026-10-18
  - Owner: in der Abhak-Liste als „Geht“ markiert
- [x] PT-DUNGEON-052 Dungeon verlassen: Anzeige wechselt zurück
  - ✅ VERIFIED 2026-10-18
  - Owner: in der Abhak-Liste als „Geht“ markiert
- [ ] PT-DUNGEON-053 Andere Instanztypen (Schlachtzug, Schlachtfeld) werden richtig benannt, falls getestet
- ~~PT-DUNGEON-054 Gruppengröße stimmt (solo, Gruppe)~~
  - RETIRED 2026-10-17 – Anzeige entfernt (Owner: PaTiGroup zeigt die Gruppe, WoW den Kampf)
- ~~PT-DUNGEON-055 Gruppenänderung (Beitritt/Verlassen) aktualisiert die Anzeige~~
  - RETIRED 2026-10-17 – Anzeige entfernt (Owner: PaTiGroup zeigt die Gruppe, WoW den Kampf)
- ~~PT-DUNGEON-056 Gruppenleitung wird richtig angezeigt, auch nach Leiterwechsel~~
  - RETIRED 2026-10-17 – Anzeige entfernt (Owner: PaTiGroup zeigt die Gruppe, WoW den Kampf)
- ~~PT-DUNGEON-057 Kampfbeginn: Kampfstatus wechselt~~
  - RETIRED 2026-10-17 – Anzeige entfernt (Owner: PaTiGroup zeigt die Gruppe, WoW den Kampf)
- ~~PT-DUNGEON-058 Kampfende: Kampfstatus wechselt zurück~~
  - RETIRED 2026-10-17 – Anzeige entfernt (Owner: PaTiGroup zeigt die Gruppe, WoW den Kampf)
- [x] PT-DUNGEON-059 Nach `/reload` in einer Instanz sofort richtige Anzeige
  - ✅ VERIFIED 2026-10-18
  - Owner: in der Abhak-Liste als „Geht“ markiert
- [x] PT-DUNGEON-073 Karte ausgeblendet (••• → Karte anzeigen): Fenster zeigt nur Instanzname und Typ; Höhe passt, kein leerer Bereich unten, nichts abgeschnitten
  - ✅ VERIFIED 2026-10-17
  - Owner: „Rest der Zeichenkarte geht auch“ (Antwort auf PT-DUNGEON-073–086)

## Karte (selbst gezeichnet)

- [x] PT-DUNGEON-074 Fenster zeigt unter Name/Typ die Werkzeugleiste und das Raster; nichts ragt über den Rand
  - ✅ VERIFIED 2026-10-17
  - Owner: „Rest der Zeichenkarte geht auch“ (Antwort auf PT-DUNGEON-073–086)
- [x] PT-DUNGEON-075 Außerhalb einer Instanz: Hinweis „Betritt einen Dungeon …“, kein Raster
  - ✅ VERIFIED 2026-10-17
  - Owner: „Rest der Zeichenkarte geht auch“ (Antwort auf PT-DUNGEON-073–086)
- [x] PT-DUNGEON-076 Im Dungeon: Linksklick malt ein Feld, gedrückt halten malt beim Ziehen weiter; die Felder liegen genau unter der Maus
  - ✅ VERIFIED 2026-10-17
  - Owner: „Rest der Zeichenkarte geht auch“ (Antwort auf PT-DUNGEON-073–086)
- [x] PT-DUNGEON-077 Rechtsklick radiert (auch mit gewähltem Boss-Werkzeug); Radier-Werkzeug radiert mit Linksklick
  - ✅ VERIFIED 2026-10-17
  - Owner: „Rest der Zeichenkarte geht auch“ (Antwort auf PT-DUNGEON-073–086)
- [x] PT-DUNGEON-078 Boss, Truhe, Gefahr, Eingang setzen: Symbol (Totenkopf, Stern, Kreuz, Dreieck) erscheint; Boden darüberziehen lässt das Symbol stehen
  - ✅ VERIFIED 2026-10-17
  - Owner: „Rest der Zeichenkarte geht auch“ (Antwort auf PT-DUNGEON-073–086)
- [x] PT-DUNGEON-079 Werkzeug-Tooltips erklären die Bedienung; gewähltes Werkzeug ist hervorgehoben
  - ✅ VERIFIED 2026-10-17
  - Owner: „Rest der Zeichenkarte geht auch“ (Antwort auf PT-DUNGEON-073–086)
- [x] PT-DUNGEON-080 „Leeren“: erster Klick zeigt „Sicher?“, zweiter Klick leert; Maus weg setzt zurück
  - ✅ VERIFIED 2026-10-17
  - Owner: „Rest der Zeichenkarte geht auch“ (Antwort auf PT-DUNGEON-073–086)
- [x] PT-DUNGEON-081 Karte bleibt nach `/reload` und Relog; ein anderer Dungeon hat eine eigene, leere Karte; zurück im ersten Dungeon ist die alte Karte wieder da
  - ✅ VERIFIED 2026-10-17
  - Owner: „Rest der Zeichenkarte geht auch“ (Antwort auf PT-DUNGEON-073–086)
- [x] PT-DUNGEON-082 ••• → Karte anzeigen blendet das Raster aus/ein, Fensterhöhe passt; Zustand bleibt nach `/reload`
  - ✅ VERIFIED 2026-10-17
  - Owner: „Rest der Zeichenkarte geht auch“ (Antwort auf PT-DUNGEON-073–086)
- [x] PT-DUNGEON-083 Testmodus zeigt eine Beispielkarte; Malen ändert dort nichts
  - ✅ VERIFIED 2026-10-17
  - Owner: „Rest der Zeichenkarte geht auch“ (Antwort auf PT-DUNGEON-073–086)
- [x] PT-DUNGEON-084 Zeichnen im Kampf: kein Lua-Fehler, keine Blockiert-Meldung; Fenster mit anderer Skalierung: Felder liegen weiter unter der Maus
  - ✅ VERIFIED 2026-10-17
  - Owner: „Rest der Zeichenkarte geht auch“ (Antwort auf PT-DUNGEON-073–086)
- [x] PT-DUNGEON-085 „Standard wiederherstellen“ lässt die gezeichneten Karten stehen
  - ✅ VERIFIED 2026-10-17
  - Owner: „Rest der Zeichenkarte geht auch“ (Antwort auf PT-DUNGEON-073–086)
- [x] PT-DUNGEON-086 Themes: Raster und Felder in allen drei Themes gut sichtbar
  - ✅ VERIFIED 2026-10-17
  - Owner: „Rest der Zeichenkarte geht auch“ (Antwort auf PT-DUNGEON-073–086)
- [x] PT-DUNGEON-087 Pfeil-Werkzeug: Klick setzt einen Pfeil nach oben, jeder weitere Klick dreht ihn um 45° (8 Richtungen,
  auch schräg); Pfeil gut erkennbar und mittig auf dem Feld; Boden darüberziehen lässt ihn stehen, Rechtsklick radiert;
  bleibt nach `/reload` in seiner Richtung
  - Owner 2026-10-17: Pfeile für den Laufweg
  - ✅ VERIFIED 2026-10-17
  - Owner: „das funktioniert auch cool“

## Combat / Sicherheit

- [ ] PT-DUNGEON-060 Kein Lua-Fehler im Kampf
- [ ] PT-DUNGEON-061 Keine `ADDON_ACTION_BLOCKED` / `ADDON_ACTION_FORBIDDEN`
- [ ] PT-DUNGEON-062 `taint.log` (`/console taintLog 1`) ohne PaTiDungeon-Eintrag

## Combined

- [ ] PT-DUNGEON-070 Zusammen mit allen PaTi-Addons geladen: kein Lua-Fehler
- [ ] PT-DUNGEON-071 Keine Slash-Command-Kollision: `/pd` und `/patidungeon` antworten nur PaTiDungeon
- [ ] PT-DUNGEON-072 Eigene Einstellungen speichern nur PaTiDungeon-Werte; Fenster erscheint in PaTiSuite
