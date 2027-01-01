# Offene Issues mit Medienbezug (Stand 01.01.2027)

Geprüft: offene Issues und PRs der genannten Repos, per Titel und Anfang des Textes. Kommentare nur stichprobenartig. Nichts wurde verschoben oder geschlossen. „Fabula“ heißt: gehört ins Lastenheft.

## Verhalten, das Fabula übernehmen muss
| Issue | Thema | In der Liste |
|---|---|---|
| benni_media#28 | Arbeitsbasis: gesammelte Entscheidungen | Grundlage |
| benni_media#24 | Denon blieb aus | G3 |
| benni_media#26 | Radio-Bedienung | X3 |
| benni_media#10 | Rolle des Apple-TV-Players in Music Assistant | Prüffrage für den Bau |
| state#33 | PS5-Videomodus | W13 |
| state#36, state#38 | PS5-Menü = Kino; Tür und Anruf sofort | E5, L5 |
| policy#30 | Boost-Höchstwert je Tagesphase | X2 |
| policy#32 | Senderplan | R7 |
| apply#47 | Pause ohne Verzögerung | X1 |
| apply#59, apply#60 | Stream-Neuaufbau, Standard-Sender | R6, R8 |
| apply#53, control#79 | Schlaf-Frist am Fernseher | S3, S6 bis S8 |

## Bekannte Fehler, die Fabula nicht wiederholen darf
| Issue | Fehler |
|---|---|
| control#87 | Subwoofer kurz aus nach HA-Neustart |
| control#86 | Radiostart wird nach erster Episode dauerhaft verworfen |
| control#48 | Start und Wiederherstellung der HomePods |
| apply#56 | Fortsetzen nach dem Fernsehen blockiert |
| policy#34 | Subwoofer und neue Tagesphasen |

## Gehört zu Somnus
control#27 bis #30, apply#35, policy#28 (Wecken über den neuen Wach-Status), einhornzentrale#29 (Schlaftaster), prisma#327, control#74.

## Abhängigkeiten außerhalb von Fabula
| Issue | Wofür |
|---|---|
| kaleido#24 | Rückkanal, auf dem Somnus Wünsche schickt |
| kaleido#30 | Einmalige Ereignisse nicht verlieren |
| kaleido#52 | Verknüpfungen statt fester Vertragsnamen |
| kaleido#54, prisma#340, prisma#378 | Mediathek, Lautstärke je Titel |
| prisma#326 | TV gilt als unbekannt |
| prisma#314, prisma#273 | Medienart, Cover |

## Wird durch Fabula überholt
apply#62, apply#64, apply#65, einhornzentrale#50 (YAML-Umzug), benni_media#8, control#52 (altes Cockpit), state#25 (alte Geräte-Auswertung).

## Nicht Fabula
- combined_mediaplayers: Anzeige auf dem Wand-Tablet.
- einhornzentrale#17: gehört zum Haushalt der Eltern.
