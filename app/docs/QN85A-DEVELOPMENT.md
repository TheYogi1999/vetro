# QN85A: Entwicklungsgrundlage

## Zielgerät und Stand

- Samsung QE65QN85AATXXN, Firmware `T-NKM2DEUC-2301.1`.
- Installation über einen Windows-PC; Tonausgabe über HDMI-eARC.
- Noch keine Installation oder Messung am Zielgerät.
- Codeprüfung auf Basis von `58970ce` (Vetro 0.7.3).

Diese Notiz trennt vorhandene Funktionen von noch offenen Untersuchungen. Sie ist keine Bestätigung, dass Root oder die hier beschriebenen Funktionen auf dem Zielgerät funktionieren. Gerätekennungen, Seriennummern, Zertifikate und rohe Diagnoseexporte gehören nicht in diesen Fork.

## Befunde aus dem Code

### HDMI-Schnellwahl

`app/service/control.js` enthält bereits `KEY_HDMI1` bis `KEY_HDMI4`, die auf die nativen `XF86DiscretHDMI*`-Tasten abgebildet werden. `app/tests/hdmi-keys.test.cjs` prüft auch die Verwendung durch physische Fernbedienungsregeln. Der Launcher hat bereits eine Sources-Seite und kann Eingänge in die Home-Reihe übernehmen; siehe [Input compatibility](INPUTS.md) und [Launcher](../../dock/README.md).

Zuerst diese Funktionen am QN85A testen. Ein zusätzlicher HDMI-Dialog ist erst sinnvoll, wenn die vorhandene Sources-Seite oder direkte Tastenbelegung den gewünschten Bedienablauf nicht abdeckt. Menüreaktion und Zeit bis zum stabilen Bild getrennt messen: eine kürzere Bedienung beseitigt nicht automatisch die HDMI-Synchronisationszeit.

### Lautstärke bei eARC

Der Pfad ist `app/service/volume-keys.js` → Launcher-FIFO → `VolumeKey` in `dock/src/Program.cs`. Bei einem externen Ausgang gibt `VolumeKey` die Lautstärketasten über `input_keyevent` an Samsung zurück und beendet bei erfolgreicher Weitergabe die eigene Verarbeitung. Der Codekommentar begründet das beim HDMI-Receiver mit der Weitergabe über HDMI-CEC. Dadurch wird der eigene Lautstärkebalken in diesem Pfad nicht angezeigt.

`dock/src/Native/Sound.cs` bindet die TV-Masterlautstärke ein. Dieser Wert ist kein nachgewiesener Lautstärkewert des eARC-Geräts. Ein Austausch des Balkendesigns oder das Entfernen der Weitergabe löst die externe Lautstärkesteuerung nicht.

Offen sind ein nachgewiesener Steuerpfad für das externe Gerät ohne Samsung-Einblendung, dessen Lautstärke-/Mute-Rückmeldung und eine gezielte Unterdrückung der Einblendung. Keine feste Lautstärke anzeigen oder nur lokal hochzählen. Den bisherigen Samsung-Pfad als Standard erhalten, bis diese Punkte am Zielgerät geprüft sind. Samsungs Audio-/CEC-Dienste nicht pauschal deaktivieren.

### Signalanzeige

`app/service/tv-settings.js` liest bereits `GetHdrStatus` über `org.tizen.tv.avoc.AvOutputControl` und enthält eine Introspektion der Methoden und Signaturen. Es gibt dort auch `GetEarcEnable` und eine Einstellung zum digitalen Audioausgabeformat. Eine eARC-Einstellung ist kein Beweis für eine aktive eARC-Verbindung; das eingestellte Audioformat ist kein Beweis für das gerade übertragene Format.

In den untersuchten Pfaden ist noch kein vollständiger Anbieter für die gewünschten HDMI-Signaldaten nachgewiesen. Am Gerät müssen die verfügbaren lesenden Schnittstellen für Eingangsauflösung, Signal-Hz, HDR und VRR ermittelt werden. Farbtiefe, Chroma, ALLM und aktives Audioformat nur hinzufügen, wenn dafür belastbare Daten vorliegen. Aus der Panelauflösung nicht auf die Eingangsauflösung schließen; Signal-Hz und Spiel-FPS getrennt halten.

## Vorgehen

1. Unverändertes Vetro auf dem Gerät installieren und Root, Neustart, HDMI-Direktwahl sowie eARC inklusive Mute und langem Tastendruck prüfen. Ohne funktionierende Basis zunächst Installation diagnostizieren.
2. Verfügbare Signaldaten zunächst lesend untersuchen. Firmwareabhängige Methodennamen, Signaturen, Einheiten und Rückgabecodes dokumentieren, bevor zusätzliche Aufrufe eingebaut werden. Keine unbekannten Setter aufrufen.
3. Einen Signaldatenanbieter mit explizitem Status für unbekannte, nicht unterstützte, veraltete und gültige Werte entwickeln. Beim Quellenwechsel alte Werte sofort verwerfen; Abfragen begrenzen und bei Nichtbenutzung stoppen.
4. Darauf eine kompakte, per Taste aufrufbare Infobox aufbauen. Zunächst nur bestätigte Felder anzeigen. Für Fehlantworten, Zeitüberschreitungen und Quellenwechsel gezielte Tests ergänzen.
5. eARC-Anpassung separat und standardmäßig ausgeschaltet entwickeln, sobald Steuerung und Rückmeldung nachgewiesen sind. Bei Fehlern muss die Fernbedienung weiter über Samsung funktionieren. Wiederholung, Loslassen, Mute und Wechsel des Audioausgangs am Gerät testen.
6. Debloating erst nach erfolgreichem Basistest, einzeln und zunächst durch Deaktivieren statt Deinstallieren.

## Bereits ausgeführte lokale Prüfungen

Auf dem unveränderten Code bestanden:

```sh
node app/tests/hdmi-keys.test.cjs
node app/tests/volume-keys.test.cjs
node app/tests/tv-settings.test.cjs
```

Dies sind Softwaretests. Sie belegen keine Hardwarekompatibilität, keine funktionierende eARC-Unterdrückung und keine verfügbaren Signaldaten auf dem QN85A. Dieser Branch ändert noch kein Laufzeitverhalten.
