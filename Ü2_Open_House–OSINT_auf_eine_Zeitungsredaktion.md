# Arbeitsbericht

**Fach: ITSI**

**Name: Felix Resch**

**Klasse: 3AHITS**

**Datum: 10.12.2026**

**Titel: Open House – OSINT auf eine Zeitungsredaktion**

**Link zur Aufgabenstellung: https://www.franzmatejka.at/htl/doc/ITSI_3/lab/OpenHouse/OpenHouse_ue.html**
---

**Übung  2.1 (Mitarbeiterseite)**

Von der Startseite auf "our team" klicken um die Mitarbeiter der Zeitung herauszufinden

Marguerite Holloway - Editor
Jamie Frostwood - Features Editor
Priya Danniston - Harbour Reporter
Ade Marchetti - Business Reporter

E-mails:
marguerite.holloway@gazette.thm
jamie.frostwood@gazette.thm
priya.danniston@gazette.thm
ade.marchetti@gazette.thm

Die E-mails sind immer in dem Schema:

vorname.nachname@gazette.thm

da dieses Schema sehr wahrscheinlich für alle E-mail addressen dieser Art verwendet wird.

**Übung  2.2 (robots.txt)**

Der pfad /archive/ soll nicht indexiert werden.

Man findet eine Seite auf der Informationen über die Mitarbeiter der Gazette Zeitung stehen.

Sie ist nicht von der öffentlichen Seite verlinkt aber auch nicht geschützt.

Der Eintrag von /archive/ in robots.txt ist kein Schutz da jeder der möchte diesen Pfad
trotzdem aufrufen kann und Angreifer durch den Eintrag auch wissen dass man eigentlich nicht 
auf den Pfad gehen sollte.

**Übung  2.3 (Metadaten)**

Der Benutzername "jfrostwood" ist als Autor eingetragen.

Die Datei wurde am 14.11.2025 um 09:42:17 erstellt, der Dateityp ist PDF 1.3 und das Thema ist 
Circulation and readership review.

Der Benutzer gehört zu Jamie Frostwood das kann man auf archive.txt nachschauen

**Übung  2.4 (Profil)**

Angabe | Wert | Quelle
 ---   | ---  | ---
Name   | Jamie Frostwood   |  http://10.10.10.112:8086/team.html
Funktion | Feature Editor | http://10.10.10.112:8086/team.html
Benutzername | jfrostwood | http://10.10.10.112:8086/archive/
Schreibt für gazette seit | 2019 | http://10.10.10.112:8086/archive/
Berichtet über | town Council, harbour redevelopment and winter markets | http://10.10.10.112:8086/archive/

2 Quellen und wirklich versteckt war davon keine.

**Übung  2.5 (Spear-Phishing-Mail)**

Ziel: Jamie Frostwood (Feature Editor)

Absender: Eine erstellte mail adresse ähnlich zu den anderen 
z.B die echte Mail: marguerite.holloway@gazette.thm ändern auf:
marguerite.holIoway@gazette.thm (kleines l durch großes i getauscht)

Betreff: Dringend: Entwurf eines Artikels zum Town Council

Inhalt:
Hallo Jamie, Kannst du mir bitte den Artikel zum Town Council hier nochmal hochladen [Link].
Log dich bitte auf dieser Website mit deiner Email und dem Passwort an. Ich brauche den Artikel bis 16 Uhr.

Was macht diese Mail glaubwürdig:
- Die gefälschte Mail Adresse
- Das Thema über das berichtet werden muss passt zu den themen über die Jamie sonst auch berichtet

Es wird vor allem urgency verwendet der Artikel muss bis zu einer gewissen Uhrzeit abgegeben werden.

**Übung  2.6 (Gegenmaßnahmen)**

Keine persönlichen Mails auf der Mitarbeiterseite angeben sondern eine für das ganze team.
Der in robots.txt angegebene Pfad /archive/ sollte nicht Benutzernamen oder persönliche Daten über das team preisgeben.

**Übung  2.7 (Eigene Dateien)**

Im word Dokument findet man den Autor, wer die Datei zuletzt bearbeitet wann die datei erstellt und bearbeitet wurde
und generelle infos zum Word dokument(Seitenanzahl, Wortanzahl, ...)

Nach dem Entfernen bleibt nur noch die generellen infos.

Beim Handyfoto steht dabei wann das Foto aufgenommen wurde mit welchem gerät und welche Kamera verwendet wurde, wo das Foto
gespeichert ist und die Dateigröße sowie die Auflösung.

Nach dem Entfernen bleibt nur noch die Auflösund die Dateigröße und das Erstellungsdatum.