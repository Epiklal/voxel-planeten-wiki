# Chat und Befehle

T oder Enter öffnet den Chat (`/` öffnet ihn gleich mit `/`). Was man schreibt, lesen alle; neue Zeilen stehen ein paar Sekunden links unten. Befehle fangen mit `/` an und gehen auch unter ihrem englischen Namen (`/gamemode`, `/give`, `/tp`, `/time`, `/kill`, `/op`, `/clear`, `/gamerule` …). `/hilfe` zeigt, welche man selbst darf.

Über der Eingabe stehen Vorschläge – Befehle (nur die, die man darf), danach je nach Stelle Spieler, Gegenstände, Spielmodi, an/aus …; **Tab** übernimmt den ersten, weiteres Tab blättert. Ohne Vorschlag steht dort, wie der Befehl geht. **Pfeil hoch/runter** holt frühere Eingaben zurück (Enter führt den letzten Befehl noch einmal aus). Statt eines Spielernamens geht **@s** (ich), **@p** (der Nächste), **@r** (ein zufälliger) und **@a** (alle – der Befehl gilt dann für jeden), z. B. `/give @a Eisenschwert 2`. **Koordinaten** wie bei `/tp 100 64 200` sind x und z auf der Würfelseite, auf der man steht, und y die Höhe (wie "Block … Schicht" in F3); `~` heißt "hier", `~5` "5 weiter", z. B. `/tp ~ ~10 ~`. An Bord einer Station oder draußen an einer Megastruktur zählt `/tp x y z` in Blöcken der Station ab ihrem Block 0, über alle Abschnitte hinweg (auch Lichtjahre weit), z. B. `/tp 0 100 268435000` vor einen riesigen Großblock.

Jeder Spieler hat einen **Rang**: Spieler, Unterstützer, Moderator oder Admin. Wer einen höheren Rang hat, darf alles, was die darunter dürfen. Wer einem anderen etwas tut (stummschalten, rauswerfen, sperren), braucht einen höheren Rang als dieser. Der Gastgeber einer eigenen Welt ist immer Admin; auf einem Server vergibt man Ränge mit `/setzerang` (oder in der Server-Konsole). Gespeichert wird in `raenge.txt` im Weltordner, Sperren in `gesperrt.txt`.

| Befehl                                             | Wer          | Was                                                                                |
| -------------------------------------------------- | ------------ | ---------------------------------------------------------------------------------- |
| /hilfe [Befehl]                                    | alle         | Welche Befehle man darf                                                            |
| /liste                                             | alle         | Wer spielt, mit Rang und Spielmodus                                                |
| /msg Spieler Text                                  | alle         | Private Nachricht (auch /tell, /w)                                                 |
| /ich Text                                          | alle         | "* Kim winkt"                                                                      |
| /rang [Spieler]                                    | alle         | Rang anzeigen                                                                      |
| /regeln                                            | alle         | Spielmodus, Schwierigkeit, was beim Tod passiert                                   |
| /zeit [query]                                      | alle         | Spielzeit anzeigen (/time)                                                         |
| /planetenname [Name\|löschen [Planet]]              | alle         | Dem fremden Planeten, bei dem man ist, einen Namen geben (ab Stufe 30, als sein Entdecker); löschen darf ihn auch ein Moderator |
| /team …                                            | alle         | Teams: gründen, einladen, beitreten, ablehnen, verlassen (auch Taste I)            |
| /standort [an\|aus]                                | alle         | Standort für alle freigeben (Taste L)                                              |
| /stumm Spieler [Minuten]                           | Unterstützer | Darf nicht mehr schreiben (Standard 10 Minuten)                                    |
| /laut Spieler                                      | Unterstützer | Darf wieder schreiben                                                              |
| /tp Spieler, /tp x y z                             | Unterstützer | Zu einem Spieler oder an eine Stelle (Admins: /tp Spieler Ziel, /tp Spieler x y z) |
| /kick Spieler [Grund]                              | Moderator    | Rauswerfen                                                                         |
| /ban Spieler [Grund], /entsperren Spieler          | Moderator    | Sperren und entsperren; /gesperrt zeigt alle                                       |
| /tphier Spieler                                    | Moderator    | Holt einen Spieler zu sich                                                         |
| /sag Text, /seed                                   | Moderator    | Nachricht an alle mit deinem Namen (/say); Seed der Welt                           |
| /spielmodus Modus                                  | Moderator    | Eigener Spielmodus: überleben, kreativ, abenteuer, zuschauer                       |
| /spielmodus Modus Spieler                          | Admin        | Spielmodus eines anderen                                                           |
| /standardmodus Modus                               | Admin        | Spielmodus für neue Spieler                                                        |
| /gib Spieler Gegenstand [Anzahl]                   | Admin        | Gegenstand geben (Name wie im Inventar, z. B. /gib Kim Kupferkabel 64)             |
| /heilen [Spieler], /töten [Spieler]                | Admin        | Volle Lebenspunkte bzw. sterben lassen                                             |
| /zeitsetzen Faktor, jetzt, vor h oder zurück h     | Admin        | Zeit ändern (wie im Zeit-Fenster)                                                  |
| /setzerang Spieler Rang                            | Admin        | Rang vergeben (/op Spieler: Admin)                                                 |
| /zeit set day\|noon\|night\|midnight               | Admin        | Uhrzeit hier: 7, 12, 19 bzw. 0 Uhr (auch Stunden oder Ticks); /zeit add Stunden    |
| /op Spieler, /deop Spieler                         | Admin        | Zum Admin machen bzw. wieder Spieler                                               |
| /leeren [Spieler] [Gegenstand]                     | Admin        | Inventar leeren (/clear), auch nur einen Gegenstand                                |
| /spielregel pvp\|keepInventory [true\|false]       | Admin        | Englisch: /gamerule                                                                |
| /schwierigkeit Stufe, /beimtod Regel               | Admin        | Schwierigkeit bzw. was beim Tod passiert                                           |
| /sonnensturm [aus\|einfach\|mittel\|schwer\|jetzt] | Admin        | Sonnenstürme einstellen oder sofort einen auslösen                                 |
| /startort [wahl\|erde\|erdaehnlich\|mond\|schwer] | Admin        | Wo neue Spieler anfangen (wahl: jeder sucht es sich beim ersten Betreten aus)       |
| /wracks [an\|aus\|jetzt\|namen\|piraten\|liste\|sperren Nr\|entsperren Nr] | Admin | Verschollene Schiffe aus dem Steam-Workshop: an/aus, gleich eins vor dir, Erbauer verbergen, Piraten in Workshop-Schiffen an/aus, Baupläne zeigen oder sperren |
| /pvp [an\|aus]                                     | Admin        | Ob sich Spieler gegenseitig verletzen können                                       |
| /schutz [steam\|zeit\|bremse\|freigabe\|notmodus\|erlauben\|code …] | Admin | Schutz gegen Bot-Konten: Steam-Pflicht, Schutzzeit neuer Spieler, Bremse für neue Namen, Freigabeliste und Einladungscodes (siehe Speichern und Mehrspieler) |
| /speichern                                         | Admin        | Welt speichern                                                                     |
| /absturztest panik\|faden\|abbruch\|speicher\|stapel\|haenger | alle | Absichtlicher Absturz ohne Speichern zum Ausprobieren des Fensters Bug Report: Panik, Hintergrundfaden stirbt, hartes Abbrechen, Speicherzugriffsfehler, Stapelüberlauf, Hänger (dann per Task-Manager beenden) |

## Alle Befehle

Die vollständige Liste, wie das Spiel sie kennt (`/hilfe Befehl` zeigt dasselbe im Spiel).

| Befehl | Andere Namen | Wer | Was |
| --- | --- | --- | --- |
| /hilfe [Befehl] | /help, /? | alle | Zeigt, welche Befehle du benutzen darfst |
| /liste | /list, /spieler | alle | Wer gerade spielt, mit Rang und Spielmodus |
| /msg &lt;Spieler&gt; &lt;Text&gt; | /tell, /w, /whisper, /flüstern | alle | Private Nachricht |
| /dyson [team\|alle] | /dysonschwarm | alle | Dein Dyson-Schwarm in jedem Sternsystem; Admins stellen ein, ob jedes Team seinen eigenen hat oder alle ihn teilen |
| /piratenquartier | /piratebase, /piratennest | alle | Wo die Piraten ihr Hauptquartier und ihre Außenposten haben (Galaxiekarte) – gefährlich: dort schicken sie dir immer neue Jäger entgegen |
| /ich &lt;Text&gt; | /me | alle | "* Name Text" an alle (z. B. /ich winkt) |
| /rang [Spieler] | /rank | alle | Zeigt den Rang (Admins: /rang &lt;Spieler&gt; &lt;Rang&gt;) |
| /regeln | /rules | alle | Spielmodus, Schwierigkeit, was beim Tod passiert, PvP |
| /verwarnungen [Spieler] | /warnings | alle | Deine Verwarnungen (Unterstützer und höher: auch die anderer Spieler) |
| /team [gründen &lt;Name&gt; \| einladen &lt;Spieler&gt; \| beitreten &lt;Name&gt; \| ablehnen \| verlassen \| rauswerfen &lt;Spieler&gt;] | /teams | alle | Teams: Wer im selben Team ist, sieht immer, wo die anderen sind und wo sie gestorben sind |
| /planetenname [&lt;Name&gt; \| löschen [Planet]] | /planetname | alle | Dem fremden Planeten, bei dem du bist, einen Namen geben: ab Stufe 30, wenn du ihn als Erster entdeckt hast (Moderatoren löschen Namen) |
| /schiffname &lt;Name&gt; | /shipname | alle | Dein Schiff umbenennen (das du steuerst oder auf dem du stehst) |
| /station [an\|aus\|bahn\|still\|frei] |  | alle | Dein Schiff zur Raumstation erklären (Andockziel, auf der Karte, Warpziel) – ohne an/aus: umschalten. bahn: kreist fest wie ein Mond, still: steht still im All, frei: fliegt wieder selbst |
| /bereich 1\|2\|füllen &lt;Block&gt;\|leeren | /area | alle | Bauhilfe auf deinem Schiff: 1 und 2 markieren die Ecken (der Block, auf dem du stehst), füllen setzt den Block überall dazwischen, wo nichts ist (im Überleben aus dem Inventar), leeren räumt aus (Kreativ); höchstens 250 000 Blöcke auf einmal |
| /wo | /pos, /where | alle | Wo du bist: Körper, Würfelseite, Block und Breite/Länge |
| /standort [an\|aus] | /location | alle | Deinen Standort für alle freigeben (ohne an/aus: umschalten) |
| /wegpunkt [setzen &lt;Name&gt; \| löschen &lt;Name&gt; \| teilen &lt;Name&gt; [Spieler\|team\|alle] \| umbenennen &lt;Name&gt; &lt;Neu&gt; \| liste] | /waypoint, /wp | alle | Wegpunkte hier setzen, löschen, teilen – im Bild und auf der Karte (M); Leerzeichen im Namen als _ |
| /zeit [set day\|noon\|night\|midnight \| add &lt;Stunden&gt; \| query] | /time | alle | Zeigt die Spielzeit; Admins stellen sie (set day = Morgen hier) |
| /stumm &lt;Spieler&gt; [Minuten] | /mute | Unterstützer | Spieler darf nicht mehr schreiben (Standard: 10 Minuten) |
| /laut &lt;Spieler&gt; | /unmute | Unterstützer | Spieler darf wieder schreiben |
| /tp &lt;Spieler&gt; \| &lt;x&gt; &lt;y&gt; &lt;z&gt; \| geo &lt;Breite&gt; &lt;Länge&gt; [Höhe] \| seite &lt;0–5&gt; &lt;x&gt; &lt;y&gt; &lt;z&gt; \| körper &lt;Name&gt; [&lt;Breite&gt; &lt;Länge&gt;] (Admins auch mit &lt;Spieler&gt; davor) | /teleport | Unterstützer | Zu einem Spieler oder an eine Stelle (x, z = Block auf der Würfelseite, y = Höhe; an einer Station: Block der Station; ~ = hier, ~5 = 5 weiter). geo: Breite/Länge in Grad (Süden und Westen negativ), auf den Boden, Höhe = Meter darüber; körper: auf einen anderen Planeten oder Mond (Leerzeichen als _), ohne Breite/Länge auf Land bei Mittag. /wo zeigt, wo du bist |
| /kick &lt;Spieler&gt; [Grund] | /rauswerfen | Moderator | Spieler rauswerfen |
| /ban &lt;Spieler&gt; [Grund] | /sperren | Moderator | Spieler sperren (auch wenn er nicht da ist) |
| /entsperren &lt;Spieler&gt; | /pardon, /unban | Moderator | Sperre aufheben |
| /gesperrt | /banlist | Moderator | Liste der gesperrten Spieler |
| /verwarnen &lt;Spieler&gt; [Grund] | /warn | Moderator | Spieler verwarnen (zählt mit, siehe /verwarnungen) |
| /tphier &lt;Spieler&gt; | /tphere | Moderator | Spieler zu dir holen |
| /spielmodus &lt;Modus&gt; [Spieler] | /gamemode, /gm | Moderator | überleben, kreativ, abenteuer, zuschauer (auch 0–3 und englisch); andere: nur Admins |
| /sag &lt;Text&gt; | /say | Moderator | Nachricht an alle in Gelb, mit deinem Namen |
| /seed | /samen | Moderator | Zeigt den Seed der Welt |
| /standardmodus &lt;Modus&gt; | /defaultgamemode | Admin | Spielmodus für neue Spieler |
| /gib &lt;Spieler&gt; &lt;Gegenstand&gt; [Anzahl] | /give | Admin | Gegenstand geben (Name wie im Inventar, Leerzeichen als _) |
| /beschwören &lt;Wesen&gt; [Anzahl] | /summon, /beschwoeren | Admin | Tier oder Monster vor dir erscheinen lassen (Kuh, Schwein, Schaf, Huhn, Sprengling, Spinne) |
| /leeren [Spieler] [Gegenstand] | /clear | Admin | Inventar leeren (oder nur diesen Gegenstand) |
| /verwarnungenloeschen &lt;Spieler&gt; | /clearwarnings | Admin | Alle Verwarnungen eines Spielers löschen |
| /heilen [Spieler] | /heal | Admin | Volle Lebenspunkte |
| /töten [Spieler] | /kill, /toeten | Admin | Spieler sterben lassen |
| /zeitsetzen &lt;Faktor&gt;, jetzt, vor &lt;h&gt; oder zurück &lt;h&gt; | /settime | Admin | Zeitraffer (0 = anhalten), auf echte Zeit stellen, vor- oder zurückspringen |
| /setzerang &lt;Spieler&gt; &lt;Rang&gt; (/op &lt;Spieler&gt;, /deop &lt;Spieler&gt;) | /setrank, /op, /deop | Admin | Rang vergeben: spieler, unterstützer, moderator, admin |
| /schwierigkeit &lt;Stufe&gt; | /difficulty | Admin | leicht, normal, schwer, hardcore |
| /beimtod &lt;Regel&gt; | /deathrule | Admin | alles, kiste, werkzeuge oder nichts |
| /pvp [an\|aus] |  | Admin | Ob sich Spieler gegenseitig verletzen können (in einer PvP-Welt sehen Admins nur im Kreativmodus, wo alle sind) |
| /piraten [aus\|neutral\|einfach\|mittel\|schwer\|sehrschwer] | /pirates | Admin | Piraten im Weltall: aus, neutral (greifen nur zurück an) oder wie schwer sie zu besiegen sind |
| /sonnensturm [aus\|einfach\|mittel\|schwer\|jetzt] | /solarstorm | Admin | Sonnenstürme: aus oder wie oft und wie stark sie kommen; jetzt löst sofort einen mit Vorwarnung aus |
| /startort [wahl\|erde\|erdaehnlich\|mond\|schwer] | /startworld | Admin | Wo neue Spieler anfangen: wahl (jeder sucht es sich beim ersten Betreten aus), die Erde oder ein fremder Planet/Mond der Welt |
| /begegnung [piraten\|händler\|konvoi\|überfall] | /encounter | Admin | Lässt Piraten, einen Händler, einen Konvoi (Frachter mit Begleitschutz) oder einen Überfall auf einen Konvoi in deiner Nähe auftauchen (nur im Weltall) |
| /wracks [an\|aus\|jetzt\|namen\|liste\|sperren &lt;Nr&gt;\|entsperren &lt;Nr&gt;] | /wrecks | Admin | Verschollene Schiffe aus dem Steam-Workshop: an/aus, jetzt eins auftauchen lassen, Erbauer verbergen, Baupläne zeigen oder sperren |
| /asteroiden [an\|aus\|jetzt] | /asteroids | Admin | Treibende Brocken in den Asteroidengürteln: an/aus, ohne Wort die Dichte hier; jetzt lässt ein dichtes Feld um dein Schiff auftauchen |
| /meteorit [Meter] | /meteorite | Admin | Lässt einen Meteoriten einschlagen: mit Zahl so viele Meter voraus, wohin du schaust, sonst irgendwo in 1–3 km; erst Feuerkugel, dann Krater mit Meteoritgestein |
| /meteoriten [an\|aus] | /meteorites | Admin | Ob ab und zu Meteoriten bei Spielern einschlagen (etwa alle halbe Stunde einer) |
| /spielregel &lt;pvp\|keepInventory&gt; [true\|false] | /gamerule | Admin | pvp, keepInventory (Inventar beim Tod behalten) |
| /passwortlöschen &lt;Spieler&gt; | /passwortloeschen, /resetpassword | Admin | Passwort eines Namens löschen (wer ihn als Nächstes benutzt, legt ein neues fest) |
| /freigeben &lt;Spieler&gt; | /unlock | Admin | Namen mit Spielstand oder Rang, aber ohne Passwort für 30 Minuten freigeben: Wer ihn dann benutzt, legt das Passwort fest |
| /schutz [steam\|zeit\|bremse\|freigabe\|notmodus\|erlauben\|entfernen\|liste\|code\|codes\|codelöschen\|neulinge\|fertig] | /protection | Admin | Zugangsschutz gegen Massen-Konten: Steam-Pflicht, Schutzzeit neuer Spieler, Bremse für neue Namen (Notmodus), Freigabeliste und Einladungscodes – jedes einzeln an/aus; ohne Wort: Übersicht |
| /speichern | /save, /save-all | Admin | Speichert die Welt |
| /schiff [Bauplan] | /ship | Admin | Stellt ein fertiges Schiff vor dich (ohne Namen: alle Baupläne) |
| /schaden [Punkte] [Radius] | /damage | Admin | Zum Ausprobieren: Explosion an dem Schiff, auf das du schaust (Standard: 300 Punkte, 1,5 m) – Risse, Lecks, Löcher |
