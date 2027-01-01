# Fabula – Bestandsliste (Entwurf 2, 01.01.2027)

Auftrag: control#85. Noch kein Lastenheft.

**Urteile:** Ü = übernehmen · Ü* = übernehmen, aber geändert · P = schon in Prisma · S = gehört zu Somnus · L = gehört zu Luma · ? = unklar

**Quellen:** State/Policy/Apply = alte Integrationen · LH = Medien-Lastenheft 3.1 · Akte = Entscheidungsakte (M30-…)

**Wie sicher:** Aus dem Code gelesen. Nichts am echten Gerät getestet.

## 1. Erkennen, was läuft

| Nr | Regel heute | Quelle | Urteil |
|---|---|---|---|
| E1 | Fernseher an/aus, mit Stromverbrauch als Ersatz | LH R11, State | P |
| E2 | Fernseher-Quelle, kurze Aussetzer werden 5 s überbrückt | State | P |
| E3 | Nach TV-Start 20 s Schonzeit, außer Apple TV ist schon bestätigt | State | ? (Technik, prüfe ich gegen Prisma) |
| E4 | PS5 an = Spielen, Spieltitel bestimmt Heimkino, Grind oder Headset | State | P |
| E5 | PS5 im Menü = Kino | State 0.14.9, deine Entscheidung | Ü (Prisma meldet das Menü schon) |
| E6 | PS5-Aussetzer 90 s halten | State | ? (laut #28 nicht ins Ziel) |
| E7 | Apple TV streamt; Systemmenüs zählen nicht | State | P |
| E8 | PC spielt (nur mit Spieltitel) | State | P |
| E9 | PC kann laufenden Fernseher verdrängen (vermutet) | State | Ü* – TV schlägt PC |
| E10 | Switch | State | ? (heute abgeschaltet, Platz lassen) |
| E11 | Privatmodus: automatisch oder per Schalter, schlägt alles | State | P |
| E12 | Abwesend erst nach 25 s | State | P |
| E13 | Ruhe: Etagentür, Anruf, stummes Lied, externer Schalter | State, Akte M30-44 | P (Tür, Lied und Anruf; Anruf als eigene Wahrheit) |

## 2. Wer spielt wo

| Nr | Regel heute | Quelle | Urteil |
|---|---|---|---|
| W1 | Bildschirm an: HomePods pausieren | Policy, LH R15 | Ü |
| W2 | Grind-Spiel und PC-Spiel: HomePods laufen weiter | Policy | Ü |
| W3 | Danach Musik bzw. Radio zurück | Policy | Ü |
| W4 | Zuhause, wach, nichts läuft, HomePods 30 s still: Radio an | Policy | Ü |
| W5 | Von Hand gestartete Musik geht vor Radio | Policy, Akte | Ü (Radio erst 10 s später zurück) |
| W6 | Von Hand gestoppt: Radio bleibt aus bis zum Aufwachen | Policy, HA-Skript | Ü |
| W7 | Abwesend: Pause, Denon aus, Sub aus; Rückkehr: weiter | Policy, Apply | Ü |
| W8 | Anwesenheit unbekannt: nichts neu starten, nichts stoppen | Policy | Ü |
| W9 | Bei den Eltern = wie zuhause | Akte M30-44 | Ü* – bei Dunkelheit Simulation |
| W10 | Privatmodus: HomePods aus | Policy | Ü |
| W11 | Ton folgt der echten Route (Netflix bleibt, auch wenn PC an) | Akte M30-44, läuft heute nicht | Ü |
| W12 | Anwesenheitssimulation mit Sprache | LH R26–29, läuft heute nicht | Ü |

| W13 | PS5-Videomodus (Knopf): geht aus bei PS5 aus/Ruhe, Spielstart oder Quellenwechsel | neu, entschieden 01.01.2027 | Ü |
| W14 | Apple TV aus, Fernseher an, PS5 läuft: zurück zur PS5 | Akte M30-33/34, bestätigt 01.01.2027 | Ü |

## 3. Lautstärke

| Nr | Regel heute | Quelle | Urteil |
|---|---|---|---|
| L1 | Grundlautstärke je Tagesphase und Gerät | Policy | Ü |
| L2 | Auf- und Abschläge je Szenario und Tätigkeit | Policy | Ü |
| L3 | Höchstwerte je Gerät und Phase, Mindestwert | Policy | Ü |
| L4 | Fenster offen: etwas leiser | Policy | Ü |
| L5 | Tür oder Anruf: sofort leise, danach zurück | Policy, Apply | Ü (Tür „möglichst sofort“) |
| L6 | Lieblingslied lauter, bis zum nächsten Lied; nicht nachts, bei Arbeit, bei Ruhe | Policy | Ü |
| L7 | Stummes Lied: HomePods auf 0 | Policy | Ü |
| L8 | Privatmodus: Denon gedeckelt | Policy | Ü |
| L9 | Von Hand lauter/leiser in Schritten | Policy | Ü |
| L10 | Handkorrektur verfällt beim Wechsel | LH R21, läuft heute nicht | Ü |
| L11 | HomePods sanft hochfahren, Denon direkt | Apply | Ü |
| L12 | Nie eine pausierte Gruppe verstellen, Denon nie auf 0 | Apply | Ü |
| L13 | Lautstärke je App und Serie | neu | P geplant (prisma#340) |

## 4. Geräte schalten

| Nr | Regel heute | Quelle | Urteil |
|---|---|---|---|
| G1 | TV einschalten, nur einmal je Nutzung (nur TV/Apple TV) | Apply, HA-Automation | Ü* – auch für PS5 |
| G2 | Eingang wählen: CEC zuerst, Logik als Ersatz | Akte M30-33 | Ü* – nur noch Fabula |
| G3 | Denon wird nie eingeschaltet (nur CEC) | benni_media#24 | Ü* – Fabula schaltet ein |
| G4 | Denon aus 90 s nach TV/PC aus | Apply | Ü |
| G5 | Denon aus 15 s nach Privatmodus, wenn niemand ihn braucht | Apply | Ü |
| G6 | TV aus: PS5 schläft (heute per CEC) | Akte | Ü* – Fabula, nie Steckdose |
| G7 | Subwoofer: aus bei Grind, Ruhe, Headset, nachts, vor 9 Uhr; Fensterregel | Policy | Ü* – zusätzlich: Denon aus, Sub aus |
| G8 | Beim Neustart Sub 60 s nicht ausschalten | Apply | ? (Fehler control#87) |
| G9 | Handwahl am TV (z. B. Live-TV) wird nicht zurückgedreht | Akte M30-34 | Ü |
| G10 | Apple TV weckt TV nur, wenn du wach oder beim Einschlafen bist | Akte M30-32 | Ü |
| G11 | PC wird nie automatisch ausgeschaltet | deine Entscheidung | Ü |

## 5. Radio und Störungen

| Nr | Regel heute | Quelle | Urteil |
|---|---|---|---|
| R1 | Senderliste mit Ersatzweg | Apply | Ü (Sender einstellbar) |
| R2 | Fehlstart: Pause, dann neuer Versuch mit wachsendem Abstand | Apply | Ü |
| R3 | Hängt oder bleibt stumm: selbst reparieren, notfalls Music Assistant neu starten (abschaltbar) | Apply | Ü |
| R4 | Radio von Hand aus der Bedienoberfläche ignoriert alle Sperren | Apply | ? (vermutlich so gewollt) |
| R6 | Jack FM und GAY FM: nach 6 h beim nächsten Titelwechsel + 15 s Stream neu aufbauen | apply#59, beschlossen, läuft heute nicht | Ü |
| R7 | Sender je Tagtyp und Tagesphase als pflegbare Matrix, neue Sender ohne Code | policy#32, geparkt | Ü (Details offen) |
| R8 | Standard-Sender für Wecken und Autostart ist Jack FM | apply#60 | Ü (einstellbar) |
| R5 | Ein Schalter „Automatik scharf“ | alle | Ü (Rückweg; kein Shadow-Modus) |

## 6. Schlafen und Wecken

| Nr | Regel heute | Quelle | Urteil |
|---|---|---|---|
| S1 | Schlaf: HomePods aus, kein Radio | Policy, Akte | S (Fabula führt aus) |
| S2 | Beim Einschlafen läuft Musik weiter, aber nichts Neues startet | Akte M30-44 | Ü |
| S3 | TV aus nach 45 min Schlaf, Warnung, verlängerbar | Apply, LH R24 | S – bis Somnus kann, übergangsweise wie heute |
| S6 | Handkorrektur der Lautstärke oder Bewegung im Flur setzt die 45 Minuten neu | control#79 | S |
| S7 | Kurzer TV-Aussetzer löscht die Frist nicht | apply#53 | S |
| S8 | Beim Ablauf gehen die Medien aus (TV, Apple TV, Denon), nicht nur der TV | Somnus §8, Entscheidung 26.10.2026 | S |
| S4 | Wecken: leise starten, hochfahren | Apply, LH R23 | S |
| S5 | Licht beim Fernsehen und Spielen | Luma §5.3 | L |

## Aus offenen Issues ergänzt
| Nr | Regel | Quelle | Urteil |
|---|---|---|---|
| X1 | Pause der HomePods beim TV-Start ohne Verzögerung | apply#47 | Ü |
| X2 | Lieblingslied-Boost mit Höchstwert je Tagesphase | policy#30, umgesetzt | Ü |
| X3 | Bedienung: sechs Sender als Kacheln, klare Lade- und Fehleranzeige | benni_media#26 | Ü (Oberfläche) |

## Bedarfsliste an Prisma und andere
1. TV schlägt PC: Prisma nimmt heute den zuletzt eingeschalteten Zweig.
2. „Headset auf“ fehlt (nur Idee).
3. Lautstärke je App/Serie muss in den Verträgen ankommen (prisma#340, Stand nicht geprüft).
4. TV gilt manchmal als „unbekannt“, obwohl er an ist (prisma#326).
5. Der Weg, auf dem Somnus Wünsche schickt, ist noch nicht gebaut.

## Geklärt
**LG → Denon ist ARC**, nicht Toslink. Belege: Akte (28.09.) und Live-Beobachtung vom 20.12. (state#32).

## Neuer gegen alt
- PS5-Menü = Kino ersetzt „Musik läuft im Menü weiter“.
- CEC aus an Apple TV und PS5 ersetzt „CEC zuerst“.
- TV schlägt PC ersetzt „zuletzt eingeschaltet gewinnt“.
- Simulation auch bei den Eltern ersetzt dort „wie zuhause“.

## Noch nicht gelesen
Nicht jede Zeile der Ausführungs- und Cockpit-Integration. Vor dem Lastenheft prüfe ich die Liste dagegen.
