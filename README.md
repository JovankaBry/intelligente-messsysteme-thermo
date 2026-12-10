# Intelligente Messsysteme: Thermischer Durchflusssensor

Gruppenprojekt für VA4 Intelligente Messsysteme (HTW Berlin, 2. Semester).

Wir entwickeln das **thermische Messmodul** für eine modulare Sensorplattform: ein Durchflussmesser für 50 bis 200 ml/h in einer Glaskapillare (0,5 mm Innendurchmesser, 1,5 mm Außendurchmesser). Die Plattform besteht aus stapelbaren runden PCB-Scheiben. Der C4D-Sensor und der optische Sensor werden von anderen Gruppen gebaut, alles läuft im FPGA zusammen.

## Projektidee

- **Ziel:** Den Durchfluss in einer dünnen Glaskapillare messen, auch ohne Luftblasen im Wasser.
- **Prinzip:** Ein Heizer erwärmt das Wasser leicht (ca. 1 K). Mehrere NTC-Temperatursensoren vor und nach dem Heizer messen die Temperatur außen am Rohr, ein weiterer sitzt am Heizer. Aus der Temperaturdifferenz folgt der Durchfluss, abgeglichen mit einer Waage.
- **Aufbau:** Ein Stapel runder Leiterplatten-Scheiben auf dem Rohr. Die Sensoren sitzen außen am Rohr, in der Mitte sitzt der Heizer (Heizpatrone im Aluminiumblock, 12 V).
- **Sensoren:** NTC-Thermistoren in einem Schmitt-Trigger-Oszillator (**SN74LVC2G14**). Die Frequenz des Rechtecksignals folgt der Temperatur, das FPGA zählt sie. Kein ADC. Nur die Umgebungstemperatur misst ein digitaler I²C-Sensor (TMP1075). Eine IMU ist nicht nötig, weil Erschütterungen die Temperaturmessung nicht beeinflussen.
- **Stand:** Entwurf. Viele Punkte sind noch offen, siehe Lastenheft.

## Skizzen

Die Abbildungen sind nicht maßstäblich.

**Messplatine (aktueller Stand):** 3D-Ansicht aus Fusion. Links die Schraubklemme J1 für den 12-V-Heizer, in der Mitte der Pmod JP1 zum FPGA, rechts der Pfostenstecker J3 zu den Scheiben, dazu 5 Schmitt-Trigger (U1 bis U5) und der MOSFET Q2.

![Messplatine](docs/abbildungen/messplatine.png)

**Scheibenstapel (aktueller Stand):** Alle Scheiben sind 1,6 mm dick. Der Stapel hat 4 Einheiten mit je einem NTC, nur Einheit 1 hat den Heizer (5 Aluminium-Platten). Am Ende folgen der Umgebungs-Ring und ein Verbreiterungs-Ring, insgesamt 43 Scheiben (ca. 68,8 mm). Die M3-Schrauben gehen durch die Laschen der Ringe.

![Scheibenstapel](docs/abbildungen/scheibenstapel.png)

## Heizer

**Aufgabe:** Ohne Heizer gibt es keinen Messeffekt, weil das Wasser überall die gleiche Temperatur hat. Der Heizer erzeugt die Temperaturdifferenz, die der Sensor messen kann.

**So funktioniert es:**
- Der Heizer gibt eine kleine, bekannte Wärmemenge an das Wasser ab (ca. 0,25 W, ca. 1 K Erwärmung bei 200 ml/h).
- Das fließende Wasser trägt die Wärme zum zweiten Sensor.
- Der Sensor vor dem Heizer misst die normale Wassertemperatur, der Sensor nach dem Heizer das erwärmte Wasser.
- Die Temperaturdifferenz der beiden Sensoren zeigt den Durchfluss.

**Abhängigkeit vom Durchfluss:**
- Langsamer Fluss: Das Wasser bleibt lange am Heizer und wird wärmer, die Differenz ist groß (ca. 4 K bei 50 ml/h).
- Schneller Fluss: Das Wasser fließt schnell vorbei und die Wärme verteilt sich auf mehr Wasser, die Differenz ist klein (ca. 1 K bei 200 ml/h).
- Ohne Durchfluss bleibt die Wärme am Heizer und breitet sich in beide Richtungen aus.

**Ausführung:** Heizpatrone RHORHT (24 V, 40 W, Ø 6 x 20 mm, Edelstahl) in einem Aluminiumblock am Rohr. Die Patrone läuft mit 12 V. Die 3,3 V vom Pmod versorgen nur die Logik.

| Größe | Wert |
|---|---|
| Versorgung Heizer | 12 V, 2 A Netzteil über die Schraubklemme J1 |
| Leistung bei 12 V | ca. 14,4 Ω, ca. 0,83 A, ca. 10 W (eigene Rechnung aus 24 V und 40 W) |
| Ziel-Leistung | ca. 0,25 W, also ca. 40-mal weniger. Tastverhältnis (PWM) ca. 2,5 % (eigene Schätzung) |
| Schalten | Low-Side-MOSFET AO3400A (Q2). HEATER_EN vom Pmod über 100 Ω ans Gate, 10 kΩ Pull-down |
| Sicherung | keine (Entscheidung der Gruppe) |
| Heizer-Temperatur | DollaTek NTC 100 kΩ (Kanal OUT5) |

**Einbau:** Die Patrone sitzt mit einer dünnen Schicht nicht leitender Wärmeleitpaste (Silikon oder Keramik, kein Metall) im Aluminiumblock. Paste nur im Heizerbereich auftragen, damit keine Wärme zu den Sensoren wandert. Kein Heißkleber, er wird bei ca. 100 °C weich.

**Wichtig:** Den Heizer nie ohne Durchfluss oder bei trockenem Rohr einschalten, sonst wird er zu heiß. Die Patrone leistet ca. 40-mal mehr als nötig, deshalb nur mit kleinem Tastverhältnis betreiben.

**Offen:** Wer erzeugt das PWM-Signal? Das FPGA (ZCU104) kann PWM in der Logik oder über EMIO liefern, der Dozent muss es auf einen Pmod-Pin (HEATER_EN, Pin 10) legen. Außerdem: Maße des Aluminiumblocks und Bohrung für die Heizer-NTC-Sonde.

## Temperaturmessung: NTC und Schmitt-Trigger

**Prinzip:** Ein NTC-Thermistor (sein Widerstand sinkt mit steigender Temperatur) bestimmt als Widerstand die Frequenz eines Schmitt-Trigger-Oszillators. Die Temperatur steckt damit in der Frequenz des Rechtecksignals. Das FPGA zählt die Flanken über den PMOD-Anschluss. Dafür braucht es keinen ADC. Nur die Umgebungstemperatur kommt von einem digitalen I²C-Sensor (TMP1075).

**Funktionsweise:**
- Der Ausgang Y des Inverters geht über den Widerstand (später der NTC) zurück auf den Eingang A. Ein Kondensator liegt zwischen A und GND.
- Der Kondensator lädt und entlädt sich über den Widerstand. Der Chip kippt an seinen zwei Schwellen und erzeugt so ein Rechtecksignal.
- Die Frequenz hängt von Widerstand und Kondensator ab (f ≈ k / (R · C)). Ändert sich der NTC-Widerstand, ändert sich die Frequenz.
- Der Chip enthält zwei Inverter: Der erste ist der Oszillator, der zweite dahinter dient als Puffer, damit das Signal sauber bleibt und Leitung und FPGA den Oszillator nicht belasten.

| Größe | Wert |
|---|---|
| Bauteil | SN74LVC2G14 (Texas Instruments), doppelter Schmitt-Trigger-Inverter (Oszillator und Puffer in einem Gehäuse) |
| Datenblatt | [`docs/datasheets/SN74LVC2G14_Doppel-Schmitt-Trigger_Datenblatt.pdf`](docs/datasheets/SN74LVC2G14_Doppel-Schmitt-Trigger_Datenblatt.pdf) |
| Versorgung | 3,3 V vom Pmod, dazu 100 nF und 1 µF parallel direkt am VCC-Pin |
| Gehäuse | SOT-23 mit 6 Pins (DBV): Pin 1 1A (Eingang Oszillator), 2 GND, 3 2A (Eingang Puffer), 4 2Y (Ausgang Puffer), 5 VCC, 6 1Y (Ausgang Oszillator) |
| Schwellen bei 3 V | VT+ 1,3 bis 2,2 V, VT− 0,6 bis 1,3 V (Datenblatt, großer Streubereich, jeder Kanal wird kalibriert) |
| Frequenz | unter 20 MHz (Grenze des Projekts) |
| Rohr-NTC | Eaton NRMR104F3950B1F, 10 kΩ bei 25 °C, B = 3950 K, Epoxidperle, am Rohr aufgeklebt (Kanäle OUT1 bis OUT4) |
| Heizer-NTC | DollaTek HT-NTC100K, 100 kΩ, Edelstahlsonde mit 2 m Kabel (Kanal OUT5, mit 150 pF). Das Kabel sollte auf ca. 20 bis 30 cm gekürzt werden, weil seine Kapazität zur Zeitkonstante zählt. |
| Kanäle | 5 (U1 bis U5), je ein Chip pro NTC |
| Kondensator Oszillator | 1 nF und 150 pF, Typ C0G (X7R driftet zu stark mit der Temperatur) |
| Umgebung | TMP1075 (I²C, Adresse 0x48) auf der Scheibe, Pull-ups 4,7 kΩ auf der Messplatine |
| Widerstände und Kondensatoren | Bauform 1206 |

**Kalibrierung:** Die Zuordnung von Frequenz zu Temperatur wird bei bekannten Temperaturen gemessen und danach im FPGA per Software angewendet.

**Offen:** Konstante k der Frequenzformel (Datenblatt oder Messung), ob ein Filterkondensator nötig ist.

## Anschluss Messplatine und Scheiben

Die Stückliste liegt in `hardware/Stueckliste_BOM.xlsx`.

**Kabel:** Ein 12-adriges Flachbandkabel (30 cm, Raster 2,54 mm) mit Buchse an beiden Enden verbindet Messplatine und Scheibe. Auf beiden Platinen sitzt ein Pfostenstecker (Box Header, 2x6, gerade) Molex 0702461201. Die Ader mit dem Farbstreifen ist Pin 1. Ein Stecker zwischen den Scheiben ginge nicht, weil die Scheiben ohne Abstand aufeinander gedrückt werden, deshalb sitzt der Stecker auf der Scheibenverlängerung.

**Pfostenstecker J3 (Messplatine und Scheibe):**

| Pin | Signal | Pin | Signal |
|---|---|---|---|
| 1 | NTC1_B | 2 | NTC1_A |
| 3 | NTC2_B | 4 | NTC2_A |
| 5 | NTC3_B | 6 | NTC3_A |
| 7 | NTC4_B | 8 | NTC4_A |
| 9 | +3,3 V | 10 | GND |
| 11 | SCL | 12 | SDA |

**Pmod JP1 (Messplatine zum FPGA, Nummerierung des Schaltplans, Entwurf):**

| Pin | Signal | Pin | Signal |
|---|---|---|---|
| 1 | OUT1 | 7 | OUT2 |
| 2 | SCL | 8 | OUT3 |
| 3 | SDA | 9 | OUT4 |
| 4 | OUT5 (Heizer-NTC) | 10 | HEATER_EN |
| 5 | GND | 11 | GND |
| 6 | +3,3 V | 12 | +3,3 V |

**Schraubklemme J1 (Heizer, 12 V):** 1 GND, 2 und 3 +12 V, 4 geschalteter Heizeranschluss (Drain von Q2), 5 und 6 Anschluss des Heizer-NTC.

**Kondensatoren:** Bauform 1206, je Kanal 100 nF und 1 µF (X7R) am VCC-Pin sowie ein C0G-Kondensator am Eingang des Oszillators (1 nF für die Rohr-NTC, 150 pF für den Heizer-NTC).

## Gruppe

- Alaa Daaboul
- Bryan Sahetapy
- Ezatullah Khalili

## Ordnerstruktur

| Ordner | Inhalt |
|---|---|
| `docs/` | Lastenheft, Zusammenfassungen, Präsentationen (am besten als PDF), Skizzen in `docs/abbildungen/`, Datenblätter in `docs/datasheets/` |
| `3D/` | 3D .STL / .STEP Datei |
| `hardware/` | Schaltpläne, PCB-Exporte (PDF, Gerber), Stückliste (`Stueckliste_BOM.xlsx`) |
| `measurements/` | Messdaten, Fotos, Diagramme |
| `research/` | Notizen zu Sensoren, Heizer und thermischen Durchflussmessern in der Industrie |

## Arbeitsregeln

- Vor dem Push immer zuerst pullen.
- Änderungen an `main` nur über einen Pull Request.
- Commit-Nachrichten kurz und klar halten.
- Die PCBs werden in Fusion (Cloud) entworfen. Committet werden die **Exporte**, nicht die Cloud-Dateien.
- PDF statt Word-Dateien verwenden, weil Git Word-Dateien nicht vergleichen kann.
- Dieses Repository ist öffentlich. Keine persönlichen Daten (zum Beispiel Matrikelnummern) und kein Material vom Dozenten ohne Rückfrage hochladen.
