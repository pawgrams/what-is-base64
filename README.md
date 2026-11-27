# Base64: Kurzüberblick

---

<h3><details><summary>&nbsp;<b>Zweck</b></summary><h6>

```
- Base64 ist ein Kodierungsverfahren
- Es wandelt Binärdaten in ASCII-Text um 
```
```
Typische Einsatzbereiche:
- E-Mail-Anhänge (MIME)
- Einbettung von Bildern in HTML/CSS
- JSON- oder API-Übertragungen (z.B. Bilder, Audio, etc)
- Datenübertragung in Textprotokollen
```
```
- Base64 ist keine Verschlüsselung !!!
- Jeder kann Base64 wieder dekodieren
```
</h6></details></h3>
<h3><details><summary>&nbsp;<b>Pros & Cons</b></summary><h6>

```
🟢 Vorteile:
- Nur ASCII-Zeichen → kompatibel mit vielen Protokollen
- Einfach zu implementieren
- Plattformunabhängig
```
```
🔴 Nachteile:
- ≈33 % größere Datenmenge als Original
- Keine Verschlüsselung (nur Kodierung)
```

</h6></details></h3>
<h3><details><summary>&nbsp;<b>Grundprinzip</b></summary><h6>
  
```
- Base64 beinhaltet 64 mögliche Zeichen zur Darstellung von Daten:
  - `A`–`Z` (26)
  - `a`–`z` (26)
  - `0`–`9` (10)
  - `/`, `+` (2)
```
```
- Zusätzlich wird '=' als Padding-Zeichen verwendet
- Base64 ist performanter als z.B. Base58
- Base58 hingegen ist geeigneter als menschenlesbares Format
```

</h6></details></h3>

---

<h3><details><summary>&nbsp;<b>Kodierungsprozess</b></summary><h6>

```
1. Binärdaten werden in 3 Byte Blöcke à 8 Bit aufgeteilt (24 Bit)
2. Diese 24 Bit werden in 4 Gruppen à 6 Bit geteilt
3. Jede 6-Bit-Gruppe wird auf ein Base64-Zeichen abgebildet
```

</h6></details></h3>
<h3><details><summary>&nbsp;<b>Beispiel</b></summary><h6>

```
- Originaltext: "Man"
- ASCII / Binär:
  - M = 01001101
  - a = 01100001
  - n = 01101110
- Zusammen:        010011010110000101101110
- Aufgeteilt:      010011 010110 000101 101110
- Dezimalwerte:    19 22 5 46
- Base64-Zeichen:  T W F u
- Ergebnis:        TWFu
```

</h6></details></h3>
<h3><details><summary>&nbsp;<b>Padding</b></summary><h6>

```
- Ist die Datenlänge kein Vielfaches von 3 Byte, wird Padding verwendet
- z.B:   Ma  →  TWE=
- z.B:   M   →  TQ==
- Gleichheitszeichen dient als Auffüller des jew. Bitblocks
```

</h6></details></h3>

---
