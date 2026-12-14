# M162 Lernjournal

<details>
<summary><b>Tag 1</b></summary>

### Was haben wir gemacht?

Wir haben angeschaut, wie man bei einer Art Bewerbung die Informationen am besten und am verständlichsten hinüberbringt. Danach haben wir Merkmalstypen und Skalentypen angeschaut.

### Merkmalstypen

Häufbar: Man kann mehrere Ausprägungen gleichzeitig haben, z. B. mehrere Hobbys.

Diskret: Man kann es zählen, es gibt nur ganze Werte, z. B. Teilnehmeranzahl.

Stetig: Man muss es messen, es gibt auch Zwischenwerte, z. B. Gewicht.

| Merkmal | Typ | Begründung |
|---|---|---|
| Haarfarbe | häufbar | Man kann mehrere Farben haben |
| Gewicht | stetig | Wird gemessen, z. B. 62,4 kg |
| Strecke | stetig | Wird gemessen, z. B. 3,7 km |
| Hobby | häufbar | Man kann mehrere Hobbys haben |
| Geschlecht | häufbar | Keine Zahl, wie Haarfarbe |
| Zeitintervall | stetig | Wird gemessen, z. B. 12,5 s |
| Berufsausbildung | häufbar | Man kann mehrere machen |
| Teilnehmeranzahl | diskret | Wird gezählt, nur ganze Zahlen |
| Wasserpegel | stetig | Wird gemessen, z. B. 1,8 m |

### Skalentypen

Nominalskala: Die Werte sind nur Namen, es gibt keine Reihenfolge. Man kann nicht rechnen. Beispiel: Haarfarbe.

Ordinalskala: Die Werte haben eine Reihenfolge, aber man kann nicht rechnen. Beispiel: Kleidergrösse S, M, L.

Kardinalskala: Die Werte sind richtige Zahlen, man kann damit rechnen. Beispiel: Gewicht.

Metrische Skala: Das Gleiche wie die Kardinalskala, nur ein anderer Name. Beispiel: Strecke.

| Merkmal | Skala | Begründung |
|---|---|---|
| Zeitdauer | Kardinalskala (metrisch) | messbar, gleiche Abstände |
| Geschlecht | Nominalskala | keine natürliche Reihenfolge |
| Kontonummer | Nominalskala | Zahl ist nur ein Name |
| Zufriedenheit (Skala 1–5) | Ordinalskala | Reihenfolge, ungleiche Abstände |
| Streckenlänge | Kardinalskala (metrisch) | messbar, gleiche Abstände |
| Haarfarbe | Nominalskala | keine natürliche Reihenfolge |
| Telefonnummer | Nominalskala | Zahl ist nur ein Name |
| Militär-Dienstrang | Ordinalskala | klare Rangfolge vorhanden |
| Wassertiefe | Kardinalskala (metrisch) | messbar, gleiche Abstände |
| Präferenzrangfolge | Ordinalskala | Rangfolge ohne Abstände |
| Geschmacksrichtung | Nominalskala | keine natürliche Reihenfolge |

### Vergleich der Datenarten

| Tätigkeit | Unstrukturiert | Wenig strukturiert | Strukturiert |
|---|---|---|---|
| Initialisieren (Struktur festlegen) | sehr einfach, keine Struktur nötig | einfach, grobe Struktur reicht | sehr schwierig, Datenmodell planen |
| Erfassen (Daten eingeben) | sehr einfach, keine Regeln | einfach, Felder flexibel | mittelschwierig, Schema einhalten |
| Mutieren (Daten ändern) | sehr schwierig, Stelle schwer zu finden | mittelschwierig, Aufbau uneinheitlich | sehr einfach, UPDATE in SQL |
| Löschen (Daten entfernen) | mittelschwierig, Teile schwer entfernbar | einfach, Feld gezielt entfernen | sehr einfach, DELETE in SQL |
| Auswerten (suchen und filtern) | sehr schwierig, keine Felder zum Filtern | mittelschwierig, Daten uneinheitlich | sehr einfach, Abfragen mit SQL |

### Redundanz

Redundanz bedeutet, dass die gleiche Information mehrfach gespeichert ist, zum Beispiel die Adresse eines Kunden in jeder seiner Bestellungen. Das braucht mehr Speicherplatz, und wenn man die Daten nur an einer Stelle ändert, widersprechen sie sich (Inkonsistenz). Darum teilt man die Daten in einer Datenbank auf mehrere Tabellen auf (Normalisierung). Ausser die Redundanz ist gewollt, zum Beispiel bei Backups zur Datensicherheit.

</details>

<details>
<summary><b>Tag 2</b></summary>

# Datentjpen
### Zahlenumwandlung (Unsigned)

1. Wandle die Dezimalzahl 27 in ihr binäres «Unsigned»-Äquivalent um.

   Antwort: 0001'1011

2. Welchem Dezimalwert entspricht unsigned 1001'0011B?

   Antwort: 147

3. Welchem hexadezimalen Wert entspricht unsigned 1011'0111B?

   Antwort: B7

4. Das letzte Oktett einer IP-Adresse lautet in Hexadezimal 3D. Welchem Binärwert entspricht dies?

   Antwort: 0011'1101

### Zahlenumwandlung (Signed)

Aufgabe 1:

```
27 ÷ 2 = 13  Rest 1
13 ÷ 2 = 6   Rest 1
6  ÷ 2 = 3   Rest 0
3  ÷ 2 = 1   Rest 1
1  ÷ 2 = 0   Rest 1
```

Von unten nach oben: 11011

In 8 Bit: 0001'1011

Aufgabe 2: -109

### Einfache numerische Datentypen

INTEGER (signed int): Ganze Zahlen mit Vorzeichen, z. B. -2, -1, 0, 1, 2

INTEGER (unsigned int): Ganze Zahlen ohne Vorzeichen (nur positiv), z. B. 0, 1, 2

FLOAT (float): Fliesskommazahlen, z. B. -2.1426, +0.1393 · 10³, -0.725 · 10⁻³

BOOLEAN (boolean): Logischer Datentyp, z. B. true, false

Normalisiertes Float-Format: x = v · m · b^e

- v = Vorzeichen (1 Bit)
- m = Mantisse (23 Bit)
- b = Basis (2)
- e = Exponent (8 Bit)
- Total: 32 Bit

### Datentypen und Wertebereich

Unsigned: 0 bis 2^n − 1

Signed: −2^(n−1) bis 2^(n−1) − 1

1. 0 bis 255 (2^8 = 256, minus 1 = 255)
2. −32'768 bis +32'767
3. 2^16 = 65'536
4. Mehr als eine Million: 2^20 = 1'048'576, also 20 Bit
5. Anzahl Werte: 999 + 999 + 1 (die Null) = 1999

   2^10 = 1024, zu wenig

   2^11 = 2048, reicht, also 11 Bit

### Aufgabe 8: 300'000'000 + 1

Ein Float kann nicht jede Zahl speichern. Bei grossen Zahlen kann er nur in Sprüngen zählen.

Schritt 1: Welche Zweierpotenz passt zu 300'000'000?

2^28 = 268'435'456, das passt (ist knapp kleiner).

Schritt 2: Wie gross sind die Sprünge?

28 − 23 = 5, also 2^5 = 32 (23 = Anzahl Mantissen-Bits beim Float).

Schritt 3: Der Float kann also nur speichern:

300'000'000, 300'000'032, 300'000'064 …

Schritt 4: 300'000'001 liegt fast genau auf 300'000'000, also wird gerundet.

Antwort: Es bleibt 300'000'000. Die +1 ist zu klein und geht verloren.

### Aufgabe 9: Boolean bei 100'000 Kunden

Ein Boolean ist nur «Ja» oder «Nein». Dafür reicht 1 Bit. Der Computer nimmt aber 1 Byte (= 8 Bit).

Theoretisch (1 Bit pro Kunde): 100'000 Bit ÷ 8 = 12'500 Byte = 12,5 kB

Real (1 Byte pro Kunde): 100'000 Byte = 100 kB

Antwort: theoretisch 12,5 kB, real 100 kB

### Aufgabe 10: Wochentag als INTEGER

Es gibt nur 7 Wochentage. Dafür braucht man keine 4 Byte, 1 Byte reicht.

Mit INTEGER (4 Byte): 5'000'000 × 4 = 20 MB

Mit TINYINT (1 Byte): 5'000'000 × 1 = 5 MB

Verschwendet: 20 − 5 = 15 MB

Antwort: Nicht sinnvoll. INTEGER braucht 4-mal mehr Speicher als nötig. Besser ist TINYINT (1 Byte).

# Alphanumerische Codes
## Auftrag 1
Nein, die Umlaute werden nicht Korrecht dargestellt.
<img width="388" height="153" alt="image" src="https://github.com/user-attachments/assets/e2e976d0-5005-49b0-9cf0-b89d5401ee90" />

## Auftrag 2
Es hat nicht mehr die Spizeial Zeichen also man kann die Nachricht jetzt lesen.
## 3
<img width="377" height="189" alt="image" src="https://github.com/user-attachments/assets/39589e06-f931-4b03-9251-bfdf3a24e404" />
## Auftrag 4
Ich kann die Datei nicht mit einem Webbrouser öffnen
</details>


<details>
<summary><b>Tag 3</b></summary>

# Datenstrukturen – Übersicht

## 1. Hashmap / Hashtabelle
**Prinzip:** Schlüssel → Wert. Eine Hashfunktion bestimmt das Fach.
**Beispiel:** Garderobe: Nummer 42 → direkt zu Haken 42.

```
hash("Lena") = 3  →  [0: Tim] [1] [2] [3: Lena]
```
✅ sehr schnelles Suchen ❌ keine Sortierung

## 2. Binärer Suchbaum
**Prinzip:** Max. 2 Kinder pro Knoten. Links kleiner, rechts grösser.
**Beispiel:** Zahlenraten mit „höher / tiefer“.

```
      8
     / \
    3   10
   / \
  1   6
```
✅ schnelles Suchen ❌ ohne Balance wird er zur Kette

## 3. Linked List / Verkettete Liste
**Prinzip:** Jeder Knoten zeigt auf den nächsten.
**Beispiel:** Schnitzeljagd.

```
[A]──→[B]──→[C]──→ null
```
✅ schnelles Einfügen/Löschen ❌ langsames Suchen

## 4. Stack / Stapelspeicher (LIFO)
**Prinzip:** Oben rein, oben raus.
**Beispiel:** Tellerstapel, Ctrl+Z.

```
[C] ← zuerst raus
[B]
[A]
```
✅ letztes Element sofort ❌ kein Zugriff auf die Mitte

## 5. Heap
**Prinzip:** Baum, Eltern immer grösser (Max-Heap) oder kleiner (Min-Heap) als Kinder.
**Beispiel:** Chef steht immer oben.

```
     50
    /  \
  30    40
```
✅ Grösstes/Kleinstes sofort ❌ beliebig suchen

## 6. PriorityQueue / Vorrangwarteschlange
**Prinzip:** Wichtigstes zuerst raus. Meist mit Heap gebaut.
**Beispiel:** Notaufnahme im Spital.

```
Rein: Finger(2), Herzinfarkt(10), Beinbruch(6)
Raus: Herzinfarkt → Beinbruch → Finger
```

## 7. Queue / Warteschlange (FIFO)
**Prinzip:** Hinten rein, vorne raus.
**Beispiel:** Kassenschlange, Drucker.

```
raus ← [A] [B] [C] ← rein
```
✅ Reihenfolge bleibt ❌ kein Zugriff auf die Mitte

## Merksätze
- **Stack** = Tellerstapel, **Queue** = Kassenschlange
- **Heap** = das Wie, **PriorityQueue** = das Was
- **Suchbaum:** links < rechts, **Heap:** oben > unten

</details>

<details>
<summary><b>Tag 4</b></summary>



</details>

<details>
<summary><b>Tag 5</b></summary>

# Entity-Relationship (Design von relationalen Datenbanken)

Themen: Redundanz und Anomalien, Kardinalitäten und Beziehungstypen, ERD zeichnen (Zehnder- und Krähenfussnotation), Primär- und Fremdschlüssel, Tabellenbeschreibungen, Zwischentabellen für netzwerkförmige Beziehungen.

## Begriffe

| Begriff | Bedeutung | Beispiel |
|---|---|---|
| Entität | Tabellenname | Personen |
| Attribut | Überschrift der Spalte | Kanton |
| Attributwert | einzelne Zelle | Jona |
| Tupel / Datensatz | ganze Zeile | 4, Egger, Anna, 2003, 8645, Jona, St. Gallen |
| Primärschlüssel (PK) | identifiziert jeden Datensatz eindeutig | P-Nr. |
| Fremdschlüssel (FK) | zeigt auf den PK einer anderen Tabelle | PLZ in Personen |
| Domäne | Datentyp / Wertebereich | VarChar, Integer |

**8 Fragen zur Tabelle «Personen»:** Personen = Entität · Kanton = Attribut · Jona = Attributwert · «4 Egger Anna 2003 8645 Jona St. Gallen» = Tupel · PK dieser Zeile = 4 · Domäne Vorname = VarChar · Jahrgang = Integer · P-Nr. = Integer.

## Inkonsistenz und Redundanz

- **Einfüge-Anomalie:** P-Nr. 2 kommt doppelt vor, kann also nicht PK sein. Ohne eindeutigen PK keine sauberen neuen Einträge.
- **Änderungs-Anomalie:** Susi Meier steht mit Wettingen und Herrliberg drin. Die Änderung wurde nur an einer Stelle gemacht (Inkonsistenz).
- **Lösch-Anomalie:** Löscht man Anna Egger, verschwindet auch der Ort Jona.
- **Unklare Domäne:** Norbert Notter hat zwei PLZ in einem Feld («8050, 8304»). Ein Feld darf nur einen Wert haben.
- **Redundanz:** «8050 Oerlikon Zürich» steht mehrmals da.

**Verbesserung:** Zwei Tabellen, **Personen** (P-Nr., Name, Vorname, Jahrgang, PLZ) und **Wohnort** (PLZ, Ort, Kanton).

## Kardinalitäten

| Zehnder | Krähenfuss | Bedeutung |
|---|---|---|
| 1 | \|\| | genau eine Entsprechung |
| c | o\| | keine oder genau eine |
| m | \|< | eine oder mehrere |
| mc | o< | keine, eine oder mehrere |

Lesen (Zehnder): Die Kardinalität bei einer Entität sagt, wie viele davon zu **einem** Element der anderen Seite gehören.
`Mutter 1 ──── m Kind`: Eine Mutter hat ein oder mehrere Kinder, jedes Kind hat genau eine Mutter.

Zehnder verwenden wir im Skript, Krähenfuss die MySQL Workbench. Weitere Notationen: Chen, IDEF1X, Bachman, Min-Max/ISO, UML.

### Beziehungstypen

- **Hierarchisch:** Auf einer Seite steht 1 (1-c, 1-m, 1-mc und umgekehrt).
- **Konditionell:** Auf einer Seite steht c, auf keiner 1 (c-c, c-m, c-mc, m-c, mc-c).
- **Netzwerkförmig:** Auf beiden Seiten m oder mc (m-m, m-mc, mc-m, mc-mc). Nicht direkt umsetzbar → **Zwischentabelle**.
- 1:1 behandeln wir noch nicht. Man kann die zwei Entitäten zu einer zusammenfassen.

**ERM:** konzeptionell, netzwerkförmige Beziehungen noch **nicht aufgelöst**. **ERD:** grafisch, Zwischentabellen **eingezeichnet**.

**Ursprüngliche Aufgabe:** `Personen mc ──── 1 Wohnort`. Eine Person wohnt an genau einem Ort, an einem Ort wohnen keine, eine oder mehrere Personen (z. B. niemand in Steinhausen). Personen.PLZ = FK, Wohnort.PLZ = PK.

## Aufgabe: Kardinalitäten

| Nr. | Beziehung | Kard. | Netzw.? | Begründung |
|---|---|---|---|---|
| 1 | Mutter : Kind | 1 : m | nein | Mutter hat mind. ein Kind, Kind hat genau eine Mutter. |
| 2 | CH-Frau : CH-Mann (verh.) | c : c | nein | Höchstens ein Ehepartner, man kann auch ledig sein. |
| 3 | Dozent : Lernender | m : m | **ja** | Dozent hat mehrere Lernende, Lernender mehrere Dozenten. |
| 4 | Bundesrat : Partei | mc : 1 | nein | Bundesrat in genau einer Partei, Partei hat 0..n Bundesräte. |
| 5 | Arzt : Fachgebiet | mc : m | **ja** | Arzt hat mind. ein Fachgebiet, Fachgebiet hat 0..n Ärzte. |
| 6 | Person : Personalnummer | 1 : c | nein | Nummer gehört genau einer Person, Person hat höchstens eine. |
| 7 | Fussballpartie : Schiri | mc : 1 | nein | Partie hat genau einen Hauptschiri, Schiri leitet 0..n Partien. |
| 8 | Person : Telefonnr. | m : mc | **ja** | Person benutzt 0..n Nummern, Nummer von 1..n Personen benutzt. |
| 9 | Fahrer : Fahrzeug | mc : m | **ja** | Fahrer fährt 1..n Fahrzeuge, Fahrzeug von 0..n Fahrern gefahren. |
| 10 | CH-Bürger : CH-Pass | 1 : c | nein | Pass gehört genau einem Bürger, Bürger hat 0 oder 1 Pass. |

## Netzwerkförmige Beziehungen auflösen

Eine Zwischentabelle macht aus mc:mc zwei Beziehungen, **1:mc** und **mc:1**. Ihre zwei FK bilden zusammen einen **zusammengesetzten PK**.

```
Student mc ──── mc Professor                                  (ERM)
Student 1 ──── mc StudentProfessor mc ──── 1 Professor        (ERD)  PK: S-ID + L-ID
```

**Norbert Notter (zwei Wohnorte):** wird zu mc:m. Die PLZ fällt aus Personen weg.
```
Personen mc ──── m Wohnort                                    (ERM)
Personen 1 ──── m PersonOrt mc ──── 1 Wohnort                 (ERD)  PK: P-Nr. + PLZ
```
PersonOrt (P-Nr. → PLZ): 1→8050, 2→5430, 3→8050, 4→8645, 5→8050, 5→8304

**Aufgabe 1, aufgelöst:**
```
Dozent 1 ──── m DozentLernender m ──── 1 Lernender      PK: Dozent-ID + Lernender-ID
Arzt 1 ──── m ArztFachgebiet mc ──── 1 Fachgebiet       PK: Arzt-ID + Fachgebiet-ID
Person 1 ──── mc PersonTelefon m ──── 1 Telefonnummer   PK: P-Nr. + Tel-ID
Fahrer 1 ──── m FahrerFahrzeug mc ──── 1 Fahrzeug       PK: Fahrer-ID + Fahrzeug-ID
```

**Aufgabe 2, weitere Beispiele (alle mc : m):**
```
Schüler 1 ──── m SchülerFach mc ──── 1 Fach
Film 1 ──── m Besetzung mc ──── 1 Schauspieler
Bestellung 1 ──── m Bestellposition mc ──── 1 Produkt   (+ Menge)
```

## Tabellenbeschreibungen

**NOT NULL:** Feld darf nicht leer sein. **UNIQUE:** Wert nur einmal in der Spalte. Ein PK ist immer NOT NULL und UNIQUE.
Kurzschreibweise unten: NN = NOT NULL, UQ = UNIQUE, (UQ)* = nur die Kombination ist UNIQUE.

### Aufgabe: Buch mc ──── 1 Autor

| Attribut | Domäne | PK | FK | NN | UQ |
|---|---|---|---|---|---|
| **Buch:** Buch-ID | Integer | X | | X | X |
| ISBN | VarChar | | | X | X |
| Titel | VarChar | | | X | |
| Erscheinungsjahr / Seitenzahl | Integer | | | | |
| Autor-ID | Integer | | X | X | |
| **Autor:** Autor-ID | Integer | X | | X | X |
| Name / Vorname | VarChar | | | X | |
| Geburtsdatum | Date | | | | |
| Nationalität | VarChar | | | | |

## Konklusion

Relationale Datenbanken liefern eine saubere, konsistente, redundanzfreie Struktur. Direkt umsetzbar sind nur hierarchische und konditionelle Beziehungen, netzwerkförmige brauchen Zwischentabellen. Nachteil: Abfragen wie «Wer wohnt im Kanton Zürich?» brauchen Joins, das kostet bei grossen Datenmengen Leistung. Je nach Problem kann NoSQL besser passen.

## Aufgabe: Musiksammlung

```
Musikgruppe 1 ──── mc Musiktitel mc ──── 1 Musikgenre
```
Ein Titel wird von genau einer Gruppe gespielt und gehört zu genau einem Genre. Gruppe und Genre haben je 0..n Titel.
**Schlüssel:** ISRC ist weltweit eindeutig. Trotzdem eigene ID als PK, ISRC auf UNIQUE.

| Attribut | Domäne | PK | FK | NN | UQ |
|---|---|---|---|---|---|
| **Musiktitel:** Titel-ID | Integer | X | | X | X |
| Name | VarChar | | | X | |
| ISRC | VarChar(12) | | | X | X |
| Dauer_Sek | Integer | | | X | |
| Favorit | Boolean | | | X | |
| Gruppe-ID / Genre-ID | Integer | | X | X | |

- **Musikgruppe:** Gruppe-ID (Integer, PK), Name (VarChar, NN, UQ)
- **Musikgenre:** Genre-ID (Integer, PK), Bezeichnung (VarChar, NN, UQ)

**Lernturbo: Musiker statt Musikgruppe.** Ein Titel hat 1..n Musiker, ein Musiker spielt 0..n Titel → netzwerkförmig.
```
ERM: Musiktitel mc ──── m Musiker
ERD: Musiktitel 1 ──── m TitelMusiker mc ──── 1 Musiker
```
Gruppe-ID fällt in Musiktitel weg.
- **Musiker:** Musiker-ID (Integer, PK), Name, Vorname (VarChar, NN)
- **TitelMusiker:** Titel-ID + Musiker-ID (Integer, PK + FK, NN, (UQ)*)

## Aufgabe: Ticketservice Stadion «Letziturm»

**Offene Fragen an Herrn Felix Muster:** Wie wird «städtisch» geprüft (PLZ oder Ausweis)? Gilt eine Saisonkarte für einen festen Platz? Wie viele Rollstuhlnischen pro Sektor, mit Nummer? Wie viele Plätze pro Reihe? Wie wird der Preis berechnet? Braucht es an der Abendkasse einen Kunden?

**Annahmen:** Rollstuhlnische = Platz mit Nummer und Merkmal «Rollstuhl». Preis = Preiskategorie des Platzes + Zuschlag des Spiels. Abendkasse ohne Account (Kunde-ID darf leer sein). Saisonkarte = fester Platz für eine Saison.

### Entitäten und Beziehungen

```
Kunde       c ──── mc Ticket          (c, weil Abendkasse ohne Kunde)
Spiel       1 ──── mc Ticket
Sitzplatz   1 ──── mc Ticket
Sektor      1 ──── m  Sitzplatz       (500 Plätze pro Sektor)
Preiskat.   1 ──── mc Sitzplatz
Mannschaft  1 ──── mc Spiel           (einmal als Heim, einmal als Gast)
Schiri      1 ──── mc Spiel
Kunde       1 ──── mc Saisonkarte
Sitzplatz   1 ──── mc Saisonkarte
```
Spiel–Sitzplatz ist mc:mc und wird über die Zwischentabelle **Ticket** aufgelöst.

### Tabellenbeschreibungen

- **Kunde:** Kunde-ID (Integer, PK) · Name, Vorname (VarChar, NN) · Geburtsdatum (Date, NN; Mindestalter 16) · E-Mail (VarChar, NN, UQ) · Passwort_Hash (VarChar, NN) · PLZ (Integer, NN) · Staedtisch, Gesperrt (Boolean, NN; «Gesperrt» für Renitente und Gewaltbereite)
- **Sektor:** Sektor-ID (Char(1), A–D, PK) · Tribuene (VarChar, NN)
- **Preiskategorie:** Kat-ID (Integer, PK) · Bezeichnung (VarChar, NN, UQ) · Grundpreis (Decimal, NN)
- **Sitzplatz:** Platz-ID (Integer, PK) · Sektor-ID (Char(1), FK, NN, (UQ)*) · Nummer (Integer 1–500, NN, (UQ)*) · Reihe (Integer, NN) · Rollstuhl (Boolean, NN) · Kat-ID (Integer, FK, NN) — *Sektor + Nummer zusammen UNIQUE
- **Mannschaft:** Mannschaft-ID (Integer, PK) · Name (VarChar, NN, UQ)
- **Schiedsrichter:** Schiri-ID (Integer, PK) · Name, Vorname (VarChar, NN)
- **Spiel:** Spiel-ID (Integer, PK) · Datum_Zeit (DateTime, NN) · Heim-ID, Gast-ID, Schiri-ID (Integer, FK, NN) · Zuschlag_Attraktivitaet (Decimal, NN)

**Ticket** (Zwischentabelle Spiel ↔ Sitzplatz)

| Attribut | Domäne | PK | FK | NN | UQ |
|---|---|---|---|---|---|
| Ticket-ID | Integer | X | | X | X |
| Spiel-ID | Integer | | X | X | (X)* |
| Platz-ID | Integer | | X | X | (X)* |
| Kunde-ID | Integer | | X | | |
| Preis | Decimal | | | X | |
| Verkaufsart | VarChar (Vorverkauf / Abendkasse) | | | X | |
| Kaufdatum | DateTime | | | X | |

\* Spiel + Platz zusammen UNIQUE, damit ein Platz pro Spiel nur einmal verkauft wird. Sektor, Reihe und Nummer kommen über Platz-ID aus Sitzplatz.

- **Saisonkarte:** Saisonkarte-ID (Integer, PK) · Kunde-ID (Integer, FK, NN) · Platz-ID (Integer, FK, NN, (UQ)*) · Saison (VarChar, z. B. 2026/27, NN, (UQ)*) · Preis (Decimal, NN) — *Platz + Saison zusammen UNIQUE
</details>

<details>
<summary><b>Tag 6</b></summary>
# Aufgabe 1: Landwirtschaft – Felder und Nutzpflanzen

## Auftrag A: Datenbankdesign

### 1. Entitäten

- Feld
- Nutzpflanze

### 2. Attribute und Domänen

**Feld**
- FeldNr → Integer
- Bezeichnung → VarChar
- Flaeche_m2 → Decimal

**Nutzpflanze**
- PflanzenNr → Integer
- Name → VarChar
- Erntezeit → VarChar

### 3. Schlüssel

- Feld: **FeldNr**, weil sie eindeutig ist
- Nutzpflanze: **PflanzenNr**, weil sie eindeutig ist

### 4. Beziehung

- Ein Feld hat **viele** Pflanzen.
- Eine Pflanze wächst auf **vielen** Feldern.

```
ERM: Feld mc ──── mc Nutzpflanze
```

Steht auf beiden Seiten «viele», ist die Beziehung **netzwerkförmig**. Dafür braucht es die Zwischentabelle **Anbau**:

```
ERD: Feld 1 ──── mc Anbau mc ──── 1 Nutzpflanze
```

- Ein Feld hat 0 bis viele Anbau-Einträge (mc). Jeder Eintrag gehört zu genau 1 Feld.
- Eine Pflanze hat 0 bis viele Anbau-Einträge (mc). Jeder Eintrag gehört zu genau 1 Pflanze.

```mermaid
erDiagram
    FELD ||--o{ ANBAU : "wird bepflanzt"
    NUTZPFLANZE ||--o{ ANBAU : "wird angebaut"
```

### 5. Tabellenbeschreibungen

**Entität: Feld**

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| FeldNr | Integer | X | | X | X |
| Bezeichnung | VarChar | | | X | |
| Flaeche_m2 | Decimal | | | X | |

**Entität: Nutzpflanze**

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| PflanzenNr | Integer | X | | X | X |
| Name | VarChar | | | X | |
| Erntezeit | VarChar | | | | |

**Entität: Anbau** (Zwischentabelle)

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| FeldNr | Integer | X | X | X | (X)* |
| PflanzenNr | Integer | X | X | X | (X)* |

\* Nur die Kombination aus FeldNr und PflanzenNr muss UNIQUE sein.

## Auftrag B: Aussaatdatum und angebaute Fläche

**Frage:** Wohin kommen das Aussaatdatum und die angebaute Fläche?

**Antwort:** In die Zwischentabelle **Anbau**.

**Warum?** Diese Angaben gehören nicht nur zum Feld und nicht nur zur Pflanze. Sie beschreiben, *welche* Pflanze auf *welchem* Feld wächst, also die Verbindung zwischen beiden.

**Entität: Anbau** (erweitert)

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| FeldNr | Integer | X | X | X | (X)* |
| PflanzenNr | Integer | X | X | X | (X)* |
| Aussaatdatum | Date | | | X | |
| Flaeche_m2 | Decimal | | | X | |

\* Nur die Kombination aus FeldNr und PflanzenNr muss UNIQUE sein.

```mermaid
erDiagram
    FELD ||--o{ ANBAU : "wird bepflanzt"
    NUTZPFLANZE ||--o{ ANBAU : "wird angebaut"
    FELD {
        int FeldNr PK
        varchar Bezeichnung
        decimal Flaeche_m2
    }
    ANBAU {
        int FeldNr PK, FK
        int PflanzenNr PK, FK
        date Aussaatdatum
        decimal Flaeche_m2
    }
    NUTZPFLANZE {
        int PflanzenNr PK
        varchar Name
        varchar Erntezeit
    }
```

> **Merksatz:** Was zu beiden Seiten gehört, kommt in die Zwischentabelle.

</details>
