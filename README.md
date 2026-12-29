# Smarte Rollladensteuerung für Home Assistant

Deutschsprachiger Home-Assistant-Blueprint zur automatischen Steuerung von Rollläden. Er vereint den täglichen Ablauf, eine flexible sonnen- und wetterabhängige Verschattung, Fenster- und Türkontakte sowie individuelle Übersteuerungsmöglichkeiten in einer Automatisierung.

**Blueprint-Version:** 2026.01  
**Home Assistant:** mindestens 2024.10.0  
**Sprache:** Deutsch

## Funktionsübersicht

| Funktion | Beschreibung |
| --- | --- |
| Automatisches Öffnen | Zeit- und helligkeitsabhängiges Hochfahren mit frühester und spätester Öffnungszeit. |
| Automatisches Schließen | Zeit- und helligkeitsabhängiges Herunterfahren mit konfigurierbarem Zeitfenster. |
| Werktagssteuerung | Unterschiedliche früheste Öffnungszeiten an Werktagen und Nicht-Werktagen. |
| Automatische Verschattung | Berücksichtigt Sonnenstand, bis zu zwei Temperatursensoren, Helligkeit und optional die Wettervorhersage. |
| Fenster und Lüftung | Reagiert auf Fensterkontakte und verwendet eine definierte Lüftungsposition. |
| Türmodus | Blockiert das normale automatische Schließen bei geöffneter, überwachten Tür. |
| Bewohner-Modus | Verhindert automatisches Öffnen während des Schlafens und kann ein ungeplantes Schließen auslösen. |
| Weihnachtsmodus | Unterdrückt das reguläre automatische Schließen. |
| Push-Benachrichtigungen | Meldet zu lange geöffnete Fenster und bietet einen Button zum Schließen des Rollladens. |
| Konfigurationsprüfung | Optionale Plausibilitätsprüfungen mit Meldungen im Home-Assistant-Systemprotokoll. |

## Funktionen im Detail

### 1. Tagesablauf

Öffnen und Schließen können unabhängig voneinander aktiviert werden. Neben der Uhrzeit kann ein Helligkeitssensor verwendet werden.

- Morgens öffnet der Rollladen frühestens zur eingestellten Uhrzeit, wenn es ausreichend hell ist. Spätestens zur definierten Öffnungszeit ist keine ausreichende Helligkeit mehr erforderlich, sofern die übrigen Bedingungen erfüllt sind.
- Abends schließt er frühestens zur eingestellten Uhrzeit, sobald es dunkel genug ist, bzw. spätestens zur definierten Schließzeit, sofern die übrigen Bedingungen erfüllt sind.
- Ein optionaler Werktags-Sensor erlaubt eine abweichende früheste Öffnungszeit an Nicht-Werktagen.
- Für den Tagesablauf kann ein eigener Helligkeitssensor hinterlegt werden. Ohne diesen wird für das Öffnen der Helligkeitssensor der Verschattung verwendet, sofern vorhanden.

### 2. Automatische Verschattung

Die Verschattung schützt Räume vor übermäßiger Sonneneinstrahlung. Die Einstellungen lassen sich für jedes Fenster individuell an dessen Ausrichtung und Umgebung anpassen.

Berücksichtigt werden:

- **Azimut:** Richtung der Sonne, ausgedrückt in Grad.
- **Elevation:** Höhe der Sonne über dem Horizont.
- **Temperatur:** Bis zu zwei optionale Temperatursensoren mit eigenen Mindestwerten.
- **Helligkeit:** Separate Ein- und Ausschaltschwellen, um häufige Bewegungen bei wechselnder Bewölkung zu reduzieren.
- **Wettervorhersage:** Optionaler Abruf der Tagesvorhersage aus einer Wetter-Entität. Die erwartete Höchsttemperatur sowie alternativ der erste Temperatursensor können zur Freigabe der Verschattung beitragen.
- **Wetterzustände:** Bei Verwendung einer Wetter-Entität lassen sich zulässige Wetterbedingungen auswählen.
- **Wartezeiten:** Separate Verzögerungen beim Starten und Beenden der Verschattung. Je nach Auslöser bzw. Situation kann die Bewegung ohne Verzögerung erfolgen.
- **Sperrschalter:** Über einen optionalen booleschen Helfer kann die Verschattung vorübergehend deaktiviert werden.

Die jeweils konfigurierten Bedingungen für die Verschattung müssen gemeinsam erfüllt sein; für die Vorhersagetemperatur gibt es die oben beschriebene alternative Freigabe. Endet die Verschattung, fährt der Rollladen je nach Fensterzustand und Einstellungen in die Offen- oder Lüftungsposition.

### 3. Fenster-, Tür- und Lüftungssteuerung

Mit einem optionalen Fenster- oder Türkontakt kann die Automatisierung auf das Öffnen und Schließen reagieren:

- Wird ein Fenster bei geschlossenem Rollladen geöffnet, kann der Rollladen in die Lüftungsposition fahren.
- Soll bei geöffnetem Fenster regulär geschlossen werden, kann stattdessen die Lüftungsposition angefahren werden.
- Wird das Fenster wieder geschlossen, kann der Rollladen aus der Lüftungsposition vollständig schließen.
- Bei Auswahl des Türmodus wird das normale automatische Schließen bei geöffneter, überwachter Tür unterbunden.

**Achtung:** Der Türmodus ist kein garantierter Aussperrschutz. Andere Steuerungswege, insbesondere der direkte Schließbefehl aus einer Push-Benachrichtigung, können die reguläre Schließprüfung umgehen. Prüfe deshalb die Konfiguration an Türen besonders sorgfältig.

### 4. Bewohner- und Weihnachtsmodus

**Bewohner-Modus:** Ein optionaler `input_boolean` oder `binary_sensor` signalisiert, ob ein Bewohner schläft. Im eingeschalteten Zustand wird das automatische Öffnen verhindert. Der Wechsel in den Schlafmodus kann bei aktiviertem automatischem Schließen auch außerhalb der üblichen Schließzeit ein Schließen auslösen.

**Weihnachtsmodus:** Ein optionaler Schalter unterdrückt das reguläre automatische Schließen, beispielsweise um beleuchtete Weihnachtsdekoration sichtbar zu lassen oder nachts länger zu lüften. Das Ausschalten des Modus löst kein automatisches Nachholen des Schließens aus. Andere Schließwege, etwa die Bewohner-Übersteuerung, sind davon nicht grundsätzlich gesperrt.

### 5. Push-Benachrichtigungen

Bei Verwendung eines Fensterkontakts und Geräten mit installierter Home-Assistant-Companion-App kann eine Benachrichtigung ausgelöst werden, wenn ein Fenster länger als die eingestellte Dauer geöffnet ist.

- Mehrere Benachrichtigungsgeräte auswählbar.
- Optionaler Bereichsname anstelle des Sensornamens.
- Optionaler Schlafmodus-Helfer zum Unterdrücken von Benachrichtigungen.
- Aktionsbutton **„Rollladen schließen“**.
- Automatisches Entfernen der Benachrichtigung nach dem Schließen des Fensters.

### 6. Positionen und manuelle Bedienung

Die Offen-, Geschlossen-, Lüftungs- und Verschattungspositionen sind frei einstellbar. Für bestimmte Positionsvergleiche kann zudem eine Toleranz von 0 bis 3 Prozentpunkten hinterlegt werden.

Ein Großteil der automatischen Bewegungen berücksichtigt die aktuelle Position des Rollladens. Die Positionsprüfungen sind jedoch je nach Funktion unterschiedlich: Die Verschattung kann beispielsweise auch aus einer Zwischenposition heraus starten, und der Schließbutton einer Benachrichtigung sendet einen direkten Schließbefehl. Die Positionslogik ist daher keine allgemeine Sperre gegen automatische Bewegungen nach jeder manuellen Bedienung.

### 7. Diagnose und Fehlerprüfung

Die optionale Konfigurationsprüfung schreibt Hinweise mit einstellbarem Log-Level in das Home-Assistant-Systemprotokoll, unter anderem zu:

- Unplausiblen Öffnungs- und Schließzeiten
- Ungültigen Azimut- und Elevationsgrenzen
- Falsch angeordneten Helligkeitsschwellen
- Widersprüchlichen Rollladenpositionen
- Nicht geeigneten Zuständen der Übersteuerungsschalter
- Fehlendem Attribut `current_position`

Diese Prüfungen erfolgen im Diagnosezweig der Automatisierung und ersetzen keinen vollständigen Funktionstest.

## Installation

1. Öffne in Home Assistant **Einstellungen → Automatisierungen & Szenen → Blueprints**.
2. Wähle **Blueprint importieren**.
3. Füge folgende URL ein:

   ```text
   https://github.com/em-ey/HA---Rolladensteuerung/blob/main/Smarte%20Rolladensteuerung%20(DE).yaml
   ```

4. Importiere den Blueprint und erstelle eine neue Automatisierung daraus.
5. Wähle die Rollladen-Entität aus und passe die gewünschten Einstellungen an.
6. Speichere die Automatisierung. Für weitere Rollläden können separate Automatisierungen auf Basis desselben Blueprints angelegt werden.

[Blueprint-Datei ansehen](Smarte%20Rolladensteuerung%20%28DE%29.yaml)

## Voraussetzungen

| Entität / Integration | Verwendung |
| --- | --- |
| `cover` mit `current_position` und Positionssteuerung | Erforderlich für die Rollladensteuerung. |
| `sun.sun` | Empfohlen für die Verschattung anhand des Sonnenstands; die Entität und ihre Azimut-/Elevationsattribute müssen verfügbar sein, wenn die Verschattung genutzt wird. |
| `sensor` | Optional für Temperatur- und Helligkeitsmessung. |
| `weather` | Optional für Tagesvorhersage und Wetterzustände; muss Tagesvorhersagen unterstützen. |
| `binary_sensor` | Optional für Fenster-/Türkontakt und Werktagssteuerung. |
| `input_boolean` oder geeigneter `binary_sensor` | Optional für Übersteuerungsfunktionen; der Benachrichtigungs-Schlafmodus verwendet einen `input_boolean`. |
| Home Assistant Companion App | Optional für Push-Benachrichtigungen. |

## Standardwerte

Die folgenden Werte sind Ausgangswerte des Blueprints und können je Automatisierung individuell angepasst werden.

| Einstellung | Standardwert |
| --- | ---: |
| Früheste Öffnungszeit (Werktag) | 06:00 Uhr |
| Früheste Öffnungszeit (Nicht-Werktag) | 07:00 Uhr |
| Späteste Öffnungszeit | 08:00 Uhr |
| Früheste Schließzeit | 16:30 Uhr |
| Späteste Schließzeit | 22:00 Uhr |
| Helligkeit zum Öffnen / Schließen | 70 lx / 10 lx |
| Offen- / Geschlossen-Position | 100 % / 0 % |
| Verschattungs- / Lüftungsposition | 25 % / 30 % |
| Azimut ein / aus | 95° / 265° |
| Elevation min. / max. | 25° / 90° |
| Mindesttemperatur (Sensor 1 und 2, falls gewählt) | 18 °C |
| Mindesttemperatur der Wettervorhersage | 20 °C |
| Helligkeit Verschattung ein / aus | 35.000 lx / 25.000 lx |
| Wartezeit Verschattung ein / aus | 5 Min. / 15 Min. |
| Benachrichtigung bei offenem Fenster | 45 Min. |

## Hinweise zur Nutzung

- Die Automatisierung reagiert auf definierte Auslöser (Uhrzeit, Sensorzustände und Ereignisse). Das manuelle Ausführen der Automatisierung ist nicht vorgesehen.
- Die Verschattung sollte je nach Fensterausrichtung, Bäumen, umliegenden Gebäuden und lokalen Wetterbedingungen angepasst werden.
- Sensoren für optionale Funktionen können grundsätzlich unbelegt bleiben. Prüfe nach dem Speichern die Automatisierung auf Fehlermeldungen.
- Nach Änderungen an der Blueprint-Datei kann der Blueprint in Home Assistant erneut importiert werden. Prüfe anschließend die daraus erstellten Automatisierungen.
- Teste alle relevanten Bewegungen und insbesondere Türen vor dem unbeaufsichtigten Einsatz.

## Versionshinweise

- **2026.01:** Aktuell im Blueprint hinterlegte Version.
- Korrektur der Spook-Warnung: Entfernung von `max_exceeded: silent` bei unverändertem Ausführungsmodus `restart` ([Pull Request #1](https://github.com/em-ey/HA---Rolladensteuerung/pull/1)).

## Feedback

Fehlerberichte, Verbesserungsvorschläge und Fragen können gerne über die [GitHub-Issues](https://github.com/em-ey/HA---Rolladensteuerung/issues) eingereicht werden.
