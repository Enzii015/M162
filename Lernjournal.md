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

### Was haben wir gemacht?

Wir haben angeschaut, wie man eine relationale Datenbank plant. Dabei ging es um Redundanz und Anomalien, um Kardinalitäten und Beziehungstypen und darum, wie man ein ERD zeichnet (Zehnder- und Krähenfussnotation). Ausserdem haben wir Primär- und Fremdschlüssel bestimmt, Tabellenbeschreibungen erstellt und netzwerkförmige Beziehungen mit Zwischentabellen aufgelöst.

## Begriffe

| Begriff | Bedeutung | Beispiel |
|---|---|---|
| Entität | Tabellenname | Personen |
| Attribut | Überschrift der Spalte | Kanton |
| Attributwert | einzelne Zelle | Jona |
| Tupel / Datensatz | ganze Zeile | 4, Egger, Anna, 2003, 8645, Jona, St. Gallen |
| Primärschlüssel (PK) | identifiziert jeden Datensatz eindeutig | P-Nr. |
| Fremdschlüssel (FK) | zeigt auf den Primärschlüssel einer anderen Tabelle | PLZ in Personen |
| Domäne | Datentyp / Wertebereich | VarChar, Integer |

## Aufgabe: 8 Fragen zur Tabelle «Personen»

1. «Personen» ist eine **Entität**.
2. «Kanton» ist ein **Attribut**.
3. «Jona» ist ein **Attributwert**.
4. Die Zeile «4 Egger Anna 2003 8645 Jona St. Gallen» ist ein **Tupel** (Datensatz).
5. Der Primärschlüssel dieser Zeile ist **4** (P-Nr.).
6. Die Domäne von «Vorname» (z. B. Susi) ist **String / VarChar**.
7. Die Domäne von «Jahrgang» (z. B. 2004) ist **Integer**.
8. Die Domäne von «P-Nr.» (z. B. 4) ist **Integer**.

## Frage: Inkonsistenz und Redundanz

In der Tabelle kommen diese Probleme vor:

- **Einfüge-Anomalie:** Die P-Nr. 2 kommt doppelt vor. Darum kann P-Nr. nicht Primärschlüssel sein. Ohne eindeutigen Primärschlüssel lassen sich keine sauberen neuen Einträge machen.
- **Änderungs-Anomalie:** Susi Meier steht zweimal drin, einmal mit Wettingen und einmal mit Herrliberg. Man hat die Änderung nur an einer Stelle gemacht, jetzt widersprechen sich die Daten (Inkonsistenz).
- **Lösch-Anomalie:** Löscht man Anna Egger, verschwindet auch der Ort Jona aus der Datenbank.
- **Unklare Domäne:** Norbert Notter hat zwei PLZ und zwei Orte in einem Feld («8050, 8304»). Ein Feld darf aber nur einen Wert haben.
- **Redundanz:** «8050 Oerlikon Zürich» steht mehrmals da.

**Verbesserung:** Man teilt die Daten auf zwei Tabellen auf, **Personen** (P-Nr., Name, Vorname, Jahrgang, PLZ) und **Wohnort** (PLZ, Ort, Kanton). Jeder Ort ist dann nur noch einmal gespeichert.

## Kardinalitäten

| Zeichen | Bedeutung |
|---|---|
| 1 | genau eine Entsprechung |
| c | keine oder genau eine Entsprechung |
| m | eine oder mehrere Entsprechungen |
| mc | keine, eine oder mehrere Entsprechungen |

So liest man es in der Zehnder-Notation: Die Kardinalität, die bei einer Entität steht, sagt, wie viele davon zu **einem** Element der anderen Seite gehören.

```
Mutter 1 ─────────── m Kind
```
Eine Mutter hat ein oder mehrere Kinder (m). Jedes Kind hat genau eine Mutter (1).

### Beziehungstypen

| | 1 | c | m | mc |
|---|---|---|---|---|
| **1** | 1-1 | 1-c | 1-m | 1-mc |
| **c** | c-1 | c-c | c-m | c-mc |
| **m** | m-1 | m-c | m-m | m-mc |
| **mc** | mc-1 | mc-c | mc-m | mc-mc |

- **Hierarchisch:** Auf einer Seite steht 1 (1-c, 1-m, 1-mc, c-1, m-1, mc-1).
- **Konditionell:** Auf einer Seite steht c, auf keiner Seite 1 (c-c, c-m, c-mc, m-c, mc-c).
- **Netzwerkförmig:** Auf beiden Seiten steht m oder mc (m-m, m-mc, mc-m, mc-mc). Diese Beziehungen kann man in einer relationalen Datenbank **nicht direkt** umsetzen, man braucht eine **Zwischentabelle**.

1:1-Beziehungen behandeln wir in diesem Modul noch nicht. Gibt es eine, kann man die zwei Entitäten zu einer zusammenfassen.

### ERM oder ERD?

- **ERM (ER-Modell):** konzeptionelle Beschreibung von Entitäten, Attributen und Beziehungen. Netzwerkförmige Beziehungen sind **noch nicht aufgelöst**, es gibt also noch keine Zwischentabellen.
- **ERD (ER-Diagramm):** die grafische Darstellung. Netzwerkförmige Beziehungen sind **aufgelöst**, die Zwischentabellen sind eingezeichnet.

### Beziehungstyp der ursprünglichen Aufgabe

Es ist eine **mc:1-Beziehung**.

```
Personen mc ─────────── 1 Wohnort
```
- Eine Person wohnt an genau einem Wohnort (1).
- An einem Wohnort wohnen keine, eine oder mehrere Personen (mc). In Steinhausen wohnt zum Beispiel niemand.

Personen.PLZ ist der **Fremdschlüssel**, Wohnort.PLZ ist der **Primärschlüssel**.

## Aufgabe: Kardinalitäten

| Nr. | Beziehung | Kardinalität | Begründung |
|---|---|---|---|
| 1 | Mutter : Kind | 1 : m | Eine Mutter hat mindestens ein Kind, ein Kind hat genau eine Mutter. |
| 2 | CH-Frau : CH-Mann (verheiratet) | c : c | In der Schweiz hat man höchstens eine Ehepartnerin oder einen Ehepartner, man kann aber auch ledig sein. |
| 3 | Dozent : Lernender | m : m | Ein Dozent unterrichtet mehrere Lernende, ein Lernender hat mehrere Dozenten. |
| 4 | CH-Bundesrat : CH-Partei | mc : 1 | Ein Bundesrat gehört genau einer Partei an, eine Partei hat keinen, einen oder mehrere Bundesräte. |
| 5 | Arzt : Fachgebiet | mc : m | Ein Arzt hat mindestens ein Fachgebiet, in einem Fachgebiet arbeiten keine, einer oder mehrere Ärzte. |
| 6 | Person : Personalnummer | 1 : c | Eine Personalnummer gehört genau einer Person, eine Person hat höchstens eine (nur wenn sie angestellt ist). |
| 7 | Fussballpartie : Schiedsrichter | mc : 1 | Eine Partie wird von genau einem Hauptschiedsrichter geleitet, ein Schiedsrichter leitet keine, eine oder mehrere Partien. |
| 8 | Person : Telefonnummer (benutzt) | m : mc | Eine Person benutzt keine, eine oder mehrere Nummern, eine Nummer (z. B. Festnetz) wird von einer oder mehreren Personen benutzt. |
| 9 | Fahrer : Fahrzeug (fährt) | mc : m | Ein Fahrer fährt ein oder mehrere Fahrzeuge, ein Fahrzeug wird von keinem, einem oder mehreren Fahrern gefahren. |
| 10 | CH-Bürger : CH-Pass | 1 : c | Ein Pass gehört genau einem Bürger, ein Bürger hat keinen oder einen Pass. |

## Netzwerkförmige Beziehungen (mc:mc)

mc:mc lässt sich in relationalen Datenbanken nicht direkt umsetzen. Eine Zwischentabelle macht daraus zwei Beziehungen: **1:mc** und **mc:1**.

```
Student mc ──── mc Professor

Student 1 ──── mc StudentProfessor mc ──── 1 Professor
```

Die Zwischentabelle StudentProfessor hat die Spalten **S-ID** und **L-ID**. Beide sind Fremdschlüssel und bilden zusammen einen **zusammengesetzten Primärschlüssel**.

### Wohnort-Problem bei Norbert Notter

Norbert hat zwei Wohnorte. Damit wird aus Personen–Wohnort eine **mc:m**-Beziehung (jede Person hat mindestens einen Wohnort):

```
Personen mc ──── m Wohnort                         (ERM)

Personen 1 ──── m PersonOrt mc ──── 1 Wohnort      (ERD)
```

| P-Nr. | PLZ |
|---|---|
| 1 | 8050 |
| 2 | 5430 |
| 3 | 8050 |
| 4 | 8645 |
| 5 | 8050 |
| 5 | 8304 |

Die PLZ fällt aus der Tabelle Personen weg. Die Zwischentabelle **PersonOrt** hat den zusammengesetzten Primärschlüssel (P-Nr., PLZ).

## Aufgabe 1: Welche Beziehungen sind netzwerkförmig?

| Beziehung | Typ | netzwerkförmig? |
|---|---|---|
| Mutter hat Kind | 1 : m | nein |
| CH-Frau in Partnerschaft mit CH-Mann | c : c | nein |
| **Dozent hat Lernende** | m : m | **ja** |
| CH-Partei hat Bundesrat | 1 : mc | nein |
| **Arzt hat Fachgebiet** | mc : m | **ja** |
| Person hat Personalnummer | 1 : c | nein |
| Schiedsrichter leitet Fussballspiel | 1 : mc | nein |
| **Person benutzt Telefonnummer** | m : mc | **ja** |
| **Fahrer benutzt Fahrzeug** | mc : m | **ja** |
| CH-Bürger hat CH-Pass | 1 : c | nein |

ERM mit Zwischentabellen:

```
Dozent m ──── m Lernender
Dozent 1 ──── m DozentLernender m ──── 1 Lernender
DozentLernender: Dozent-ID (PK, FK), Lernender-ID (PK, FK)

Arzt mc ──── m Fachgebiet
Arzt 1 ──── m ArztFachgebiet mc ──── 1 Fachgebiet
ArztFachgebiet: Arzt-ID (PK, FK), Fachgebiet-ID (PK, FK)

Person m ──── mc Telefonnummer
Person 1 ──── mc PersonTelefon m ──── 1 Telefonnummer
PersonTelefon: P-Nr. (PK, FK), Tel-ID (PK, FK)

Fahrer mc ──── m Fahrzeug
Fahrer 1 ──── m FahrerFahrzeug mc ──── 1 Fahrzeug
FahrerFahrzeug: Fahrer-ID (PK, FK), Fahrzeug-ID (PK, FK)
```

## Aufgabe 2: Weitere netzwerkförmige Beziehungen

**Schüler : Fach (mc : m)**: Ein Schüler besucht mehrere Fächer, ein Fach wird von keinem, einem oder mehreren Schülern besucht.
```
ERM: Schüler mc ──── m Fach
ERD: Schüler 1 ──── m SchülerFach mc ──── 1 Fach
```

**Film : Schauspieler (mc : m)**: In einem Film spielen mehrere Schauspieler, ein Schauspieler spielt in keinem, einem oder mehreren Filmen.
```
ERM: Film mc ──── m Schauspieler
ERD: Film 1 ──── m Besetzung mc ──── 1 Schauspieler
```

**Bestellung : Produkt (mc : m)**: Eine Bestellung enthält mindestens ein Produkt, ein Produkt kommt in keiner, einer oder mehreren Bestellungen vor.
```
ERM: Bestellung mc ──── m Produkt
ERD: Bestellung 1 ──── m Bestellposition mc ──── 1 Produkt
Bestellposition: Bestell-ID (PK, FK), Produkt-ID (PK, FK), Menge
```

## ERD-Notationen: Zehnder und Krähenfuss

| Zehnder | Krähenfuss | Bedeutung |
|---|---|---|
| 1 | \|\| | genau eins |
| c | o\| | null oder eins |
| m | \|< | eins oder mehrere |
| mc | o< | null, eins oder mehrere |

Zehnder verwenden wir im Skript, Krähenfuss verwendet die MySQL Workbench. Daneben gibt es weitere Notationen: Chen, IDEF1X, Bachman, Min-Max/ISO und UML.

Personen–Wohnort in Krähenfussnotation:

```mermaid
erDiagram
    WOHNORT ||--o{ PERSONEN : "wohnt in"
```

Mit Zwischentabelle:

```mermaid
erDiagram
    PERSONEN ||--|{ PERSONORT : hat
    WOHNORT ||--o{ PERSONORT : "ist Wohnort von"
```

## Tabellenbeschreibungen

- **NOT NULL:** Das Feld darf nicht leer sein.
- **UNIQUE:** Der Wert darf in der Spalte nur einmal vorkommen.
- Ein Primärschlüssel ist immer NOT NULL und UNIQUE.

## Aufgabe: Buch : Autor (mc : 1)

```
Buch mc ──── 1 Autor
```

**Entität: Buch**

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| Buch-ID | Integer | X | | X | X |
| ISBN | VarChar | | | X | X |
| Titel | VarChar | | | X | |
| Erscheinungsjahr | Integer | | | | |
| Seitenzahl | Integer | | | | |
| Autor-ID | Integer | | X | X | |

**Entität: Autor**

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| Autor-ID | Integer | X | | X | X |
| Name | VarChar | | | X | |
| Vorname | VarChar | | | X | |
| Geburtsdatum | Date | | | | |
| Nationalität | VarChar | | | | |

## Konklusion

Mit einer relationalen Datenbank bekommt man eine saubere, konsistente und redundanzfreie Datenstruktur. Umsetzen kann man darin nur hierarchische und konditionelle Beziehungen. Netzwerkförmige Beziehungen muss man deshalb mit Zwischentabellen auflösen.

Der Nachteil: Bei Abfragen wie «Welche Personen wohnen im Kanton Zürich?» müssen die Tabellen wieder zusammengeführt werden (Join). Bei grossen Datenmengen kostet das Leistung. Deshalb muss man je nach Problem entscheiden, ob eine relationale oder eine NoSQL-Datenbank besser passt.

## Aufgabe: Musiksammlung

**Entitäten:** Musiktitel, Musikgruppe, Musikgenre

**Beziehungen:**
- Musiktitel mc ──── 1 Musikgruppe: Ein Titel wird von genau einer Gruppe gespielt, eine Gruppe hat keinen, einen oder mehrere Titel.
- Musiktitel mc ──── 1 Musikgenre: Ein Titel gehört genau zu einem Genre, ein Genre hat keinen, einen oder mehrere Titel.

```
Musikgruppe 1 ──── mc Musiktitel mc ──── 1 Musikgenre
```

```mermaid
erDiagram
    MUSIKGRUPPE ||--o{ MUSIKTITEL : spielt
    MUSIKGENRE ||--o{ MUSIKTITEL : "gehört zu"
```

**Schlüssel:** Als Schlüssel kommt der ISRC-Code in Frage, weil er weltweit eindeutig ist. Ich nehme trotzdem eine eigene ID als Primärschlüssel und setze ISRC auf UNIQUE.

**Entität: Musiktitel**

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| Titel-ID | Integer | X | | X | X |
| Name | VarChar | | | X | |
| ISRC | VarChar(12) | | | X | X |
| Dauer_Sek | Integer | | | X | |
| Favorit | Boolean | | | X | |
| Gruppe-ID | Integer | | X | X | |
| Genre-ID | Integer | | X | X | |

**Entität: Musikgruppe**

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| Gruppe-ID | Integer | X | | X | X |
| Name | VarChar | | | X | X |

**Entität: Musikgenre**

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| Genre-ID | Integer | X | | X | X |
| Bezeichnung | VarChar | | | X | X |

### Zusatz für Lernturbos: Musiker statt Musikgruppe

Ein Titel wird von einem oder mehreren Musikern gespielt (m), ein Musiker spielt keinen, einen oder mehrere Titel (mc). Das ist netzwerkförmig, also braucht es eine Zwischentabelle.

```
ERM: Musiktitel mc ──── m Musiker
ERD: Musiktitel 1 ──── m TitelMusiker mc ──── 1 Musiker
```

```mermaid
erDiagram
    MUSIKTITEL ||--|{ TITELMUSIKER : "wird gespielt von"
    MUSIKER ||--o{ TITELMUSIKER : spielt
    MUSIKGENRE ||--o{ MUSIKTITEL : "gehört zu"
```

In der Tabelle Musiktitel fällt Gruppe-ID weg.

**Entität: Musiker**

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| Musiker-ID | Integer | X | | X | X |
| Name | VarChar | | | X | |
| Vorname | VarChar | | | X | |

**Entität: TitelMusiker**

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| Titel-ID | Integer | X | X | X | (X)* |
| Musiker-ID | Integer | X | X | X | (X)* |

\* Nur die Kombination aus Titel-ID und Musiker-ID muss UNIQUE sein.

## Aufgabe: Ticketservice Stadion «Letziturm»

### Analyse: Offene Fragen an Herrn Felix Muster

- Wie wird «städtisch» geprüft? Über die PLZ des Wohnorts oder einen Ausweis?
- Gilt eine Saisonkarte für einen festen Sitzplatz?
- Wie viele Rollstuhlnischen gibt es pro Sektor, und haben sie auch eine Nummer?
- Wie viele Sitzplätze hat eine Reihe? Daraus ergibt sich die Reihe.
- Wie genau wird der Preis berechnet (Preiskategorie × Zuschlag für die Attraktivität)?
- Braucht es beim Abendkassenverkauf einen Kunden?

### Annahmen

- Eine Rollstuhlnische ist ein Platz mit einer Nummer, zusätzlich mit dem Merkmal «Rollstuhl».
- Der Ticketpreis ergibt sich aus der Preiskategorie des Platzes und dem Zuschlag des Spiels.
- An der Abendkasse wird ohne Account verkauft, das Ticket hat dann keinen Kunden (Kunde-ID darf leer sein).
- Eine Saisonkarte gilt für einen festen Platz während einer Saison.

### Entitäten und Beziehungen

```
Kunde       1 ──── mc Ticket          (Ticket gehört c Kunde → Abendkasse)
Spiel       1 ──── mc Ticket
Sitzplatz   1 ──── mc Ticket
Sektor      1 ──── m  Sitzplatz       (500 Plätze pro Sektor)
Preiskat.   1 ──── mc Sitzplatz
Mannschaft  1 ──── mc Spiel  (als Heim)
Mannschaft  1 ──── mc Spiel  (als Gast)
Schiri      1 ──── mc Spiel
Kunde       1 ──── mc Saisonkarte
Sitzplatz   1 ──── mc Saisonkarte
```

Spiel–Sitzplatz ist eine netzwerkförmige Beziehung (mc:mc). Ein Spiel hat viele Plätze, und ein Platz wird für viele Spiele verkauft. Aufgelöst wird sie über die Zwischentabelle **Ticket**.

```mermaid
erDiagram
    KUNDE |o--o{ TICKET : kauft
    SPIEL ||--o{ TICKET : "für"
    SITZPLATZ ||--o{ TICKET : "für"
    SEKTOR ||--|{ SITZPLATZ : hat
    PREISKATEGORIE ||--o{ SITZPLATZ : bestimmt
    MANNSCHAFT ||--o{ SPIEL : "Heim"
    MANNSCHAFT ||--o{ SPIEL : "Gast"
    SCHIEDSRICHTER ||--o{ SPIEL : leitet
    KUNDE ||--o{ SAISONKARTE : besitzt
    SITZPLATZ ||--o{ SAISONKARTE : "für"
```

### Tabellenbeschreibungen

**Entität: Kunde**

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| Kunde-ID | Integer | X | | X | X |
| Name | VarChar | | | X | |
| Vorname | VarChar | | | X | |
| Geburtsdatum | Date | | | X | |
| E-Mail | VarChar | | | X | X |
| Passwort_Hash | VarChar | | | X | |
| PLZ | Integer | | | X | |
| Staedtisch | Boolean | | | X | |
| Gesperrt | Boolean | | | X | |

Das Geburtsdatum braucht es, um das Mindestalter von 16 Jahren zu prüfen. Mit «Gesperrt» kann man Renitenten und Gewaltbereiten den Ticketkauf verweigern.

**Entität: Sektor**

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| Sektor-ID | Char(1) (A–D) | X | | X | X |
| Tribuene | VarChar | | | X | |

**Entität: Preiskategorie**

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| Kat-ID | Integer | X | | X | X |
| Bezeichnung | VarChar | | | X | X |
| Grundpreis | Decimal | | | X | |

**Entität: Sitzplatz**

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| Platz-ID | Integer | X | | X | X |
| Sektor-ID | Char(1) | | X | X | (X)* |
| Nummer | Integer (1–500) | | | X | (X)* |
| Reihe | Integer | | | X | |
| Rollstuhl | Boolean | | | X | |
| Kat-ID | Integer | | X | X | |

\* Sektor-ID und Nummer sind zusammen UNIQUE, denn jeder Sektor nummeriert von 1 bis 500.

**Entität: Mannschaft**

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| Mannschaft-ID | Integer | X | | X | X |
| Name | VarChar | | | X | X |

**Entität: Schiedsrichter**

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| Schiri-ID | Integer | X | | X | X |
| Name | VarChar | | | X | |
| Vorname | VarChar | | | X | |

**Entität: Spiel**

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| Spiel-ID | Integer | X | | X | X |
| Datum_Zeit | DateTime | | | X | |
| Heim-ID | Integer | | X | X | |
| Gast-ID | Integer | | X | X | |
| Schiri-ID | Integer | | X | X | |
| Zuschlag_Attraktivitaet | Decimal | | | X | |

**Entität: Ticket** (Zwischentabelle Spiel ↔ Sitzplatz)

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| Ticket-ID | Integer | X | | X | X |
| Spiel-ID | Integer | | X | X | (X)* |
| Platz-ID | Integer | | X | X | (X)* |
| Kunde-ID | Integer | | X | | |
| Preis | Decimal | | | X | |
| Verkaufsart | VarChar (Vorverkauf / Abendkasse) | | | X | |
| Kaufdatum | DateTime | | | X | |

\* Spiel-ID und Platz-ID sind zusammen UNIQUE, damit ein Platz pro Spiel nur einmal verkauft wird. Sektor, Reihe und Nummer, die auf dem Ticket stehen, kommen über Platz-ID aus der Tabelle Sitzplatz.

**Entität: Saisonkarte**

| Attribut | Domäne | PK | FK | NOT NULL | UNIQUE |
|---|---|---|---|---|---|
| Saisonkarte-ID | Integer | X | | X | X |
| Kunde-ID | Integer | | X | X | |
| Platz-ID | Integer | | X | X | (X)* |
| Saison | VarChar (z. B. 2026/27) | | | X | (X)* |
| Preis | Decimal | | | X | |

\* Platz-ID und Saison sind zusammen UNIQUE.

</details>
