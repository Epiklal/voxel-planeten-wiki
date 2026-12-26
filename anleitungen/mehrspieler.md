# Speichern und Mehrspieler

Gespielt wird immer über einen Server – im Einzelspieler läuft er unsichtbar im selben Programm. Er speichert alle 30 Sekunden und beim Beenden (Fenster schließen oder Strg+C im Terminal).

- **Einzelspieler** zeigt alle Welten: zuletzt gespielte oben, mit "vor 5 Minuten" bzw. "gestern" und Spielmodus; Mausrad, Leiste oder Pfeiltasten zum Blättern, oben ein Suchfeld. Anklicken wählt aus, **Doppelklick** oder Enter spielt. Darunter: Spielen, Neue Welt erstellen (eigene Seite mit Name, Seed, Welttyp, Startort, Spielmodus, Schwierigkeit, Regel beim Tod, PvP, Piraten, Strom), **Umbenennen**, **Löschen** (mit Rückfrage; die Welt kommt in den Ordner `welten-geloescht` daneben – wer sich vertan hat, schiebt sie von dort zurück nach `welten`).
- Spielstände liegen unter `~/.local/share/voxel-planeten/welten/<Name>` (Windows: `%APPDATA%\voxel-planeten\welten\<Name>`).
- Gespeichert wird nur, was Spieler verändert haben, dazu Positionen und Spielzeit. Das Gelände selbst entsteht aus dem Seed jedes Mal wieder genau gleich.
- **Startort** (beim Erstellen wählbar, später mit `/startort`): wo neue Spieler anfangen. Standard ist **Freie Wahl**: Wer eine Welt oder einen Server zum ersten Mal betritt, kann sich im Ladebildschirm aussuchen, wo er anfängt. Zuerst zeigt die **Galaxienkarte** (wie im Spiel) die Erde und 15 fremde Startkörper der Welt als farbige Ringe: je fünf erdähnliche Planeten, erdähnliche Monde und schwere Exoplaneten, davon drei in der Milchstraße und zwei in anderen Galaxien (herauszoomen), jeder in einem anderen Sternsystem. Wer woanders anfangen will, klickt einfach irgendeinen Stern an (auch in anderen Galaxien, oder sucht ihn bzw. einen Körper wie „Mars“): Seine Planeten und Monde mit Boden kommen dann mit in die Liste. Dort gibt es keine Atemluft und oft auch keine Tiere; das Thermometer zeigt, wie heiß oder kalt es wird. Ein Klick auf einen Ring öffnet seine Seite: links alle Orte mit Schwerkraft, Temperatur, Tageslänge, Größe und wie vielen Spielern dort, rechts die **Planetenkarte** des Körpers (ziehen dreht, Mausrad zoomt, „Zur Galaxie“ zurück). Ein Klick auf die Karte setzt den **Startpunkt**, die Kapsel landet dort bzw. auf dem nächsten Land. Wer nicht wählen will, nimmt **Normal starten** (Erde, Stelle wie ohne Wahl). Fest einstellen lässt sich: auf der **Erde**, auf einem **erdähnlichen Planeten**, einem **erdähnlichen Mond** oder einem **schweren Exoplaneten** (Super-Erde, 1,4- bis 2,5-fache Schwerkraft: man springt gerade noch einen Block hoch, Stürze tun mehr weh). Der fremde Körper liegt irgendwo in der Milchstraße und folgt aus dem Seed; er hat dichte Luft (ohne Sauerstoff: draußen braucht man den Raumanzug), gemäßigte Temperaturen und Tiere wie die Erde. In der Kapsel liegt die **Überlebensausrüstung**: Raumanzug, Steinziegel, Glas und Eisentüren für ein dichtes Haus, Setzlinge mit Erde und Knochenmehl, Steinwerkzeug, Fackeln, Brot und Wasser. Ohne Bett wacht man nach dem Tod wieder dort auf (bei freier Wahl dort, wo man selbst angefangen hat). Welten von vor dem Startort fangen auf der Erde an.
- **Fallschirm:** Neben der Kapsel liegt ihr zerrissener Fallschirm – orange-weiße Bahnen, Leinen bis zur Kapsel. Wer ein Stück abbaut, packt den ganzen Schirm ein und hat einen **Fallschirm** (sonst an der Werkbank aus weißer Wolle, Faden und Leder). Im freien Fall öffnet ihn die Sprungtaste (nicht mit Jetpack); er braucht gut eine Sekunde zum Entfalten, dann sinkt man auf der Erde mit 5,5 m/s und landet ohne Schaden. Wie stark er bremst, hängt an der Luft: in dünner Luft (Mars) sinkt man viel schneller, ohne Luft geht er nicht auf. Nach der Landung ist er wieder eingepackt; die anderen sehen den offenen Schirm über einem.
- **Angepasste Tiere fremder Welten:** Wo es genug Energie und eine Möglichkeit zum Leben gibt (fester Boden, Luft mit 0,3–5 bar, Wärme vom Stern zwischen −33 und 57 °C), leben eigene Tiere – auch auf anderen fremden Planeten und Monden, nicht nur auf dem Startkörper. Jede Welt hat zehn Arten, acht friedliche und zwei Nachträuber, aus einem Baukasten von je zehn Arten Beinen (Säulen, Stelzen, Kniebeine, Insektenbeine, Sprungbeine, Tentakel, Stummel, Hufe, Krallen, Polster), Oberkörpern, Armen (Scheren, Sicheln, Flügel, Fühler …), Köpfen (Augenstiele, Rüssel, Hammerkopf, Hörner …) und Schwänzen (Peitsche, Keule, Fächer, Skorpionstachel …) zufällig zusammengesetzt, dazu Muster (Streifen, Flecken, Sattel, Bauchbinde) und stufenlos verschiedener Körperbau, Kopf- und Armgröße – so gibt es fast unendlich viele verschiedene Tiere. Angepasst an ihre Welt: auf schweren klein, flach und stämmig auf vielen kurzen Beinen, auf leichten hochbeinig, auf kalten mit Fell, in der Farbe der Pflanzen dort; der Räuber ist dunkel, hat rote Augen und Fangzähne. Sie geben **Fremdfleisch** (roh, im Ofen gebraten) und **Fremdhaut** (an der Werkbank zu Leder); man lockt und züchtet sie mit Samen. Auf erdähnlichen Welten leben dazu auch Tiere von der Erde.
- **Welttyp** (beim Erstellen wählbar, bleibt der Welt für immer):
  - **Realistisch** (Standard im Menü): Kontinente mit klaren Küsten (Strand, flacher Schelf, dann Tiefsee) statt eines Gewirrs aus Seen und Inseln, etwa halb Land, halb Meer; Gebirgsketten mit verschneiten Gipfeln, Hochländer; **Flüsse wie in echt**: Sie entspringen dort, wo genug Regen zusammenkommt (auch im Gebirge), fließen immer bergab zum Meer, kleine münden in größere (danach so breit wie beide), Wüsten haben wenige, feuchte Gegenden viele; große Ströme werden mehrere hundert Meter breit und schlängeln sich in Mäandern. Sie liegen in eigenen Tälern mit Flussebene, im Gebirge in engen Tälern; ihr Wasser steht auf der Höhe des Landes (nicht auf Meereshöhe) und fällt flussabwärts in kleinen Stufen, an denen es ein Stück weit überfließt wie eine Stromschnelle, im Kalten ist es oben gefroren. Das Bett ist aus Sand und Kies. Unterwasserhöhlen an den Küsten. **Höhlen wie in echt**: gehäuft in Höhlengebieten (ein paar hundert Meter bis Kilometer groß, dazwischen festes Gestein), mit Tunneln, weiten Gängen in Stockwerken alle 40 m und tief unten Hallen, auf der Erde mit Tropfsteinen an Decke und Boden. Die Eingänge führen mitten in ein Höhlengebiet. Gebirge und große Höhen haben nur wenige Höhlen, und an steilen Hängen bleiben die Gänge weit genug im Berg, statt seitlich herauszukommen. Auch **Monde und Gesteinsplaneten** haben hier ihr echtes Gelände, an der echten Stelle und in echter Größe: Krater in allen Größen (der Mond, Merkur, Kallisto und Rhea übersät, Venus, Io und Europa fast ohne), die dunklen Mare des Mondes mit Tycho, Copernicus und dem Südpol-Aitken-Becken; auf dem Mars Olympus Mons, die Tharsis-Vulkane, Valles Marineris, Hellas, Argyre und das nördliche Tiefland; Caloris auf Merkur, Ishtar Terra, Maxwell Montes und Maat Mons auf der Venus; auf Io dunkle Vulkansenken und der rote Ring um Pele; Europas Risse; Ganymeds Rillen und dunkle Regionen; Valhallas Ringe auf Kallisto; Herschel auf Mimas; die Tigerstreifen von Enceladus; Titans Dünen und Seen; Iapetus mit dunkler Vorderseite und Äquatorgrat; Plutos Herz aus Stickstoffeis mit Eisbergen; Charons rote Polkappe; Occator und Ahuna Mons auf Ceres. Alles in **echter Höhe**: Olympus Mons ist 21 km hoch, der Everest knapp 9 km, das Meer im Schnitt 3,7 km tief, Krater so tief wie in echt (Tycho fast 5 km) – siehe die Tabelle "Höhen, Bauhöhe und Grabtiefe" bei den Himmelskörpern. Auf der Erde wird es nach oben hin kälter: Wald, darüber Tundra, ab etwa 3 km Schnee (in den Tropen erst ab 6 km).
  - **Klassisch**: die erste Fassung (viel Meer, Inseln und Seen; Monde und Planeten mit sanften Hügeln). Welten von vor dem Welttyp sind klassisch.
  - **Realistisch (flach)**: So waren realistische Welten bis Oktober 2026 – alle Höhen gestaucht auf −112 bis 360 m. Nicht mehr wählbar; solche Welten bleiben, wie sie sind.
- Beim nächsten Start ist man wieder dort, wo man aufgehört hat.

**Mit Freunden spielen** (im selben Netzwerk, also am selben Router/WLAN):

1. Gastgeber: eigene Welt starten, im Spiel **Esc → "Für andere öffnen"**. Das Pause-Menü zeigt danach die Adresse(n), unter denen die Welt erreichbar ist. (Oder gleich im Hauptmenü: Mehrspieler → "Eigene Welt öffnen".)
2. Mitspieler: Hauptmenü → **Mehrspieler**. Offene Spiele im Netzwerk erscheinen nach 1–2 Sekunden in der Liste – anklicken. Taucht nichts auf: die Adresse aus dem Pause-Menü des Gastgebers eintippen → "Beitreten".

Jeder Name kann nur einmal gleichzeitig spielen (Name im Mehrspieler-Menü).

**Passwort**: Jeder Name gehört dem, der ihn zuerst mit Passwort benutzt – sonst könnte jeder unter deinem Namen beitreten und an dein Inventar, Geld und deinen Rang.

- Beim ersten Beitreten mit einem Namen tippst du im Mehrspieler-Menü unter dem Namen ein Passwort ein (mindestens 8 Zeichen). Damit ist der Name auf diesem Server an das Passwort gebunden. Hat ein Name schon einen Spielstand, Rang oder ein Konto, aber noch kein Passwort (alte Welten, Rang per Konsole vergeben), muss ein Admin ihn erst mit `/freigeben Kim` für 30 Minuten freigeben – sonst bekäme ihn, wer zuerst kommt.
- Spielst du denselben Namen auf mehreren Rechnern (z. B. Hauptrechner, Laptop und Windows-PC): Auf jedem Rechner einmal dasselbe Passwort eintippen. Danach merkt sich der Rechner den Schlüssel (in `anmeldung.txt` im Spielstand-Ordner, nicht das Passwort selbst), und das Feld darf leer bleiben – es zeigt "gespeichert".
- Falsches Passwort: Der Server lehnt ab und das Menü sagt es. Nach 5 falschen Versuchen für einen Namen von einer Adresse muss man dort 30 Sekunden warten (wer von woanders kommt, etwa du selbst, ist davon nicht ausgesperrt).
- Der Rechner merkt sich auch, welcher Server zu welcher Anmeldung gehört (`server-anmeldungen.txt` daneben). Fragt ein anderer Server mit der Anmeldung eines bekannten Servers nach (so könnte er sich mit deinem Namen dort einloggen), bricht das Spiel ab: "Dieser Server benutzt die Anmeldung von …". Ist es wirklich derselbe Server (z. B. über eine andere Adresse), hilft im Menü "Trotzdem beitreten".
- Passwort vergessen? Ein Admin löscht es mit `/passwortlöschen Kim` (in der Server-Konsole ohne `/`); in den nächsten 30 Minuten legt Kim ein neues fest.
- **Mit Steam** braucht es kein Passwort – bei Steam-Freunden und auf eigenen Servern: Steam weist dein Konto aus, und der Name gehört beim ersten Mal deinem Steam-Konto (`steamkonten.txt` im Weltordner). Ein anderes Steam-Konto bekommt ihn nicht, und ohne Steam (nur mit einem Passwort) auch niemand. Hat der Name schon ein Passwort, fragt das Spiel einmal danach, danach reicht Steam. Ein Admin kann den Namen mit `/freigeben` für 30 Minuten an jemand anderen weitergeben. Eigene Server prüfen das Steam-Konto über die Prüfstelle auf dem Update-Server (`…/exogrid/steam-pruefen`, abschalten mit `EXOGRID_STEAM_PRUEFSTELLE=aus`). Geht das gerade nicht, fragt das Spiel wie ohne Steam nach dem Passwort.
- Die Verbindung zum Server ist verschlüsselt, und die Anmeldung gilt nur für genau diese Verbindung: Ein fremder Server kann sie nicht an einen anderen weiterreichen.
- Die eigene Welt (Einzelspieler und der Gastgeber selbst) braucht kein Passwort.
- Der Server speichert keine Passwörter, nur einen öffentlichen Schlüssel je Name (`passwoerter.txt` im Weltordner). Das Passwort verlässt nie deinen Rechner.

**Schutz gegen Bot-Konten**: Damit niemand mit vielen schnell angelegten Namen einen Server überrennt, gibt es vier Schalter, jeden einzeln an und aus (`/schutz`, gespeichert in `zugang.txt` im Weltordner). Sie gelten nur für **neue** Namen von draußen: bekannte Spieler, das Heimnetz und mit `/freigeben` freigegebene Namen merken nichts davon.

- **Steam-Pflicht** (`/schutz steam an|aus`, Standard aus): neue Namen nur mit Steam-Konto – jedes Konto kostet ein gekauftes Spiel. Braucht die Steam-Prüfstelle (siehe oben).
- **Schutzzeit** (`/schutz zeit <Minuten>|an|aus`, Standard 60 Minuten): In ihrer ersten Spielzeit können neue Spieler nichts Fremdes kaputt machen – keine Blöcke abbauen, die andere gebaut haben, keine fremden Bauwerke öffnen oder abbauen, keine fremden Schiffe kapern oder umbauen (auch nicht mit dem Großblock-Werkzeug), niemanden verletzen, nicht mit Schiffswaffen schießen, kein TNT setzen oder anzünden. Gelände und alles Selbstgebaute geht ganz normal. `/schutz neulinge` zeigt, wer noch drin ist, `/schutz fertig <Name>` beendet sie früher.
- **Bremse** (`/schutz bremse <Anzahl>|an|aus`, Standard 20): höchstens so viele neue Namen je Stunde auf dem ganzen Server (zusätzlich zu 5 je Adresse). Kommen mehr, nimmt der Server 30 Minuten lang keine neuen Namen an (Notmodus, Admins im Spiel bekommen eine Meldung); `/schutz notmodus an|aus` schaltet ihn von Hand.
- **Freigabe** (`/schutz freigabe an|aus`, Standard aus): neue Namen nur von der Freigabeliste (`/schutz erlauben <Name>`, `entfernen`, `liste`) oder mit Einladungscode. `/schutz code [Anzahl] [Tage]` erzeugt einen (Standard: einmal, 7 Tage), `/schutz codes` zeigt sie. Der Eingeladene tippt den Code beim ersten Beitreten ins Feld „Code“ im Mehrspieler-Menü. Freigegebene und Eingeladene kommen auch an Steam-Pflicht und Bremse vorbei.

`/schutz` allein zeigt, was gerade an ist.

**Klappt es nicht?**

| Meldung / Problem                                                | Ursache und Abhilfe                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| ---------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Windows: "Die Firewall hat einige Features dieser App blockiert" | Kommt nur beim Gastgeber, wenn er seine Welt öffnet (bzw. beim Server): Das Spiel will Verbindungen von Mitspielern annehmen. "Zulassen" klicken. Fremder Code läuft dabei nicht – übers Netz kommen nur Spieldaten (Blöcke, Positionen, Chat). Mitspieler fragt Windows nicht (die Spielsuche lauscht auf keinem Port).                                                                                                                                          |
| "Verbindung abgelehnt"                                           | Der Gastgeber hat seine Welt nicht geöffnet (Esc → "Für andere öffnen") oder die Adresse gehört zu einem anderen Rechner.                                                                                                                                                                                                                                                                                                                                         |
| "Keine Antwort" / Zeitüberschreitung                             | Meist die Firewall beim Gastgeber. Windows: beim ersten Öffnen "Zugriff zulassen" klicken. Wurde das abgelehnt: Windows-Sicherheit → Firewall- und Netzwerkschutz → "Zugriff von App durch Firewall zulassen" → ExoGrid Industry bei "Privat" anhaken. Das Netzwerk sollte in Windows als "Privat" eingestellt sein, nicht "Öffentlich". Linux mit Firewall: TCP 25600 und UDP 25601 freigeben (z. B. `sudo ufw allow 25600/tcp` und `sudo ufw allow 25601/udp`). |
| Spiel fehlt in der Liste, Adresse eintippen klappt               | Der Router leitet die Suche (UDP-Broadcast) nicht weiter – kein Problem.                                                                                                                                                                                                                                                                                                                                                                                          |
| Gar nichts geht                                                  | Gäste-WLAN oder "AP-Isolation" am Router trennt die Geräte voneinander.                                                                                                                                                                                                                                                                                                                                                                                           |
| "andere Spielversion"                                            | Beide brauchen denselben Stand des Spiels.                                                                                                                                                                                                                                                                                                                                                                                                                        |

Ports: TCP 25600 (Spiel), UDP 25601 (Spielsuche). Übers Internet: Am Router TCP 25600 zum Gastgeber weiterleiten oder ein virtuelles Netz wie ZeroTier oder Tailscale benutzen (dann funktioniert auch die Spielsuche).

**Dedizierter Server** (ohne Fenster, z. B. auf einem zweiten Rechner):

```bash
./ExoGrid-Industry-Server --world server-welt --port 25600 [--seed 42]
# neue Welt mit Schwierigkeit und Regel beim Tod (alles, kiste, werkzeuge, nichts):
./ExoGrid-Industry-Server --world harte-welt --schwierigkeit schwer --beim-tod kiste
# Welttyp einer neuen Welt (Standard: realistisch):
./ExoGrid-Industry-Server --world alte-art --welttyp klassisch
# Startort einer neuen Welt: wahl, erde, erdaehnlich, mond oder schwer (Standard: wahl):
./ExoGrid-Industry-Server --world fremd --startort schwer
# Strom aus Kohle und Brennstäben in einer neuen Welt: reichlich, leicht, normal, knapp (Standard: normal):
./ExoGrid-Industry-Server --world wenig-strom --strom knapp
# großer Server: mehr Spieler gleichzeitig (Standard 100) und größere Teams (Standard 16):
./ExoGrid-Industry-Server --world gross --spieler 200 --teamgroesse 20
```

In der Server-Konsole gehen alle Chat-Befehle (ohne `/`, die Konsole darf alles), dazu `stop` (speichern und beenden); Strg+C speichert auch. Zum Beispiel: `liste`, `speichern`, `zeit 100` (Zeitraffer ×100; `zeit 0` hält an, `zeit 0,5` halb so schnell), `zeit jetzt` (echte Zeit), `zeit vor 24` (Stunden), `setzerang Kim moderator`, `kick Max Spam`, `ban Max`. Wie früher geht auch `admin Kim`, `admin weg Kim` und `admins`; eine alte `admins.txt` wird übernommen. Mitspieler finden den Server im Mehrspieler-Menü (`--name` legt fest, wie er dort heißt).

**Eigene Welt als Server, ohne selbst zu spielen** (auch in der Android-App): Einzelspieler → Welt wählen → „Als Server starten“. Das Fenster zeigt Adresse, Spielerzahl und Log und nimmt Befehle an (`list`, `admin <Name>` …); „Server stoppen“ speichert. Auf dem Handy bleibt der Bildschirm an – am besten ans Ladekabel.

## Server-ISO (eigener Rechner als Server)

Auf einen USB-Stick schreiben (`dd`, Ventoy, Rufus, balenaEtcher), alten PC davon starten, „ExoGrid-Server installieren“ wählen. Gefragt wird nur nach der Festplatte (**wird komplett gelöscht**) und einem Passwort für den Benutzer `exogrid`; die Installation braucht Internet. Danach läuft der Server-Verwalter als Dienst: **Dashboard im Browser** unter `http://<Adresse>:25610` (Konsole, Spieler, Welten, Sicherungen, Updates), Neustart nach Absturz, stündliche Sicherung, Updates auf freigegebene Versionen (Spieler bekommen 60 s vorher Bescheid), Sicherheitsupdates von Debian, SSH. Der Bildschirm zeigt die Adressen; das Dashboard-Passwort verrät `exogrid passwort` nach dem Anmelden (`exogrid hilfe` zeigt den Rest).

Wer den Rechner selbst lieber im Browser verwaltet, wählt stattdessen „ExoGrid-Server + Cockpit installieren“: dasselbe, dazu [Cockpit](https://cockpit-project.org) unter `https://<Adresse>:9090` (Anmeldung als `exogrid`): Neustart, Logs, Dienste, Updates, Festplatten und ein Terminal. Den Port nur im eigenen Netz offen lassen – wer dort hineinkommt, hat mit dem Passwort von `exogrid` vollen Zugriff auf den Rechner.

Der Verwalter kann das Auto-Update auch sonst: im Dashboard unter Einstellungen „Freigegebene Updates selbst einspielen“ oder `--auto-update an`; die Kachel „Updates“ prüft und aktualisiert auf Knopfdruck.

## Serververbund (mehrere Server, nie alle aus)

Mehrere dedizierte Server können sich eine Welt teilen. Einer ist **Hauptserver** und spielt die Welt, die anderen sind **Partner**: Sie halten einen Spiegel des Weltordners (nach jedem Speichern abgeglichen, nur geänderte Dateien) und spielen selbst nichts. Der Hauptserver bestimmt, welcher Partner sein **Stellvertreter** ist.

- `stop` (oder Strg+C) am Hauptserver: Er bringt den Spiegel des Stellvertreters auf den letzten Stand und übergibt ihm die Rolle. Die Spieler verbinden sich von selbst neu und spielen an derselben Stelle weiter – ohne Ladebild, Welt und Grafik bleiben, nur die Verbindung wird getauscht (merkt man als kurzes Stocken).
- Stürzt der Hauptserver ab, übernimmt der Stellvertreter nach 10 Sekunden ohne Lebenszeichen ab seinem Spiegel (verloren geht höchstens, was seit dem letzten Speichern passiert ist, alle 30 s). Die Spieler versuchen es 90 Sekunden lang reihum bei allen Servern des Verbunds; das Spiel läuft dabei weiter, oben steht „Der Server wird gewechselt …“.
- Jeder Server lässt sich einzeln abschalten und wieder starten; ein Partner reiht sich von selbst wieder ein.

Dafür bekommt jeder Server im Weltordner eine eigene `verbund.txt`:

```text
name: PC
schluessel: ein-langes-gemeinsames-geheimnis
partner: Laptop 192.168.178.161:25602
# optional: port: 25602 (Verbund-Port, Standard Spielport + 2;
#   --verbund-port beim Serverstart geht vor)
# optional: spieladresse: spiel.example.org:25600 (so erreichen Spieler diesen Server)
# optional: schiedsrichter: https://<rechner>.ts.net/exogrid/schiedsrichter
```

Alle Server eines Verbunds brauchen denselben Schlüssel (mindestens 16 Zeichen) und je einen eigenen Namen. Wer Hauptserver wird, entscheidet der neueste Weltstand (steht in `verbund-stand.txt`); fehlt der Server mit dem neuesten Stand, warten die anderen – `verbund uebernehmen` in der Konsole macht trotzdem diesen zum Hauptserver. `verbund` zeigt Rollen, Spiegelstand und Last (Takt, Bandbreite, Spieler). Eine Welt mit anderer Geschichte wird nie überschrieben, sondern als `<Welt>.verbund-alt-<Zeit>` beiseitegelegt. Die Verbindung zwischen den Servern ist geprüft (niemand kann unterwegs etwas ändern), aber nicht verschlüsselt – übers Internet nur per VPN (z. B. Tailscale). Spieler über das Internet brauchen `spieladresse`, sonst bekommen sie die Adresse im eigenen Netz.

**Schiedsrichter (gegen doppelte Hauptserver):** Bricht nur die Verbindung zwischen zwei Servern ab, hielte jeder den anderen für abgestürzt, und beide spielten weiter – was einer davon spielt, ginge beim Wiedersehen verloren. Mit `schiedsrichter:` in der `verbund.txt` (der Update-Server hat einen unter `…/exogrid/schiedsrichter`) meldet sich jeder Server dort alle 2 Sekunden. Bevor einer übernimmt, fragt er nach: Hat sich der andere vor kurzem noch gemeldet, lebt er, und es wird nicht übernommen. Ab drei Servern gilt außerdem: Sieht ein dritter Server den angeblich Ausgefallenen noch, übernimmt auch niemand. Ist der Schiedsrichter selbst nicht erreichbar, wird nach einer Minute trotzdem übernommen. Mit Schiedsrichter dauert eine Übernahme nach einem Absturz etwa 15 statt 10 Sekunden.

**Sternsysteme und Planeten an Partner abgeben:** Der Hauptserver kann ein fremdes Sternsystem oder einen Planeten unseres Sonnensystems samt seinen Monden an einen Partner abgeben, der es dann selbst spielt (Konsole: `zone abgeben <Stern-Nummer oder Planet> <Partner>`, z. B. `zone abgeben Mars B` – ein Mond nimmt seinen Planeten mit –, zurück mit `zone zurueck <…>`, `zone` zeigt, wer was spielt). Die Erde mit dem Mond bleibt immer beim Hauptserver. Der Partner startet dafür einen **Zonenserver** auf seinem Spielport, mit eigenem Weltordner `<Welt>.zone`. Die Zone zieht mit allem um: Gelände und Bauten, Schiffe, Tiere, Luft – und die Spieler, die dort sind. Wer danach in das System warpt oder in den Einflussbereich des Planeten fliegt, zieht samt Schiff, Angedocktem und Besatzung zum Partner um, auch mitten im Flug mit seiner Geschwindigkeit; wer die Zone verlässt, zurück zum Hauptserver. Meldet sich jemand beim falschen Server an, wird er weitergeleitet. Auch das geht ohne Ladebild. Schaltet man den Partner ab, gibt er seine Systeme erst zurück (mit den Spielern) und geht dann aus; wird er selbst Hauptserver, nimmt er sie in sein Spiel. Von einem abgegebenen System aus geht es nur zurück ins Sonnensystem oder zu anderen Körpern dort, nicht direkt zu einem weiteren Stern. Systeme mit Frachthäfen oder Dyson-Empfängern bleiben vorerst beim Hauptserver. Hat ein Zonenserver kein System mehr, geht er aus (bis zum nächsten).

**Über die Grenze sehen:** Schiffe nahe am Rand einer Planetenzone sieht man auch vom anderen Server aus (als Schatten: sehen ja, betreten oder beschießen geht erst, wenn man selbst auf der Seite ist). Spieler auf anderen Servern erscheinen auf Karte und Radar wie sonst auch – Teammitglieder, wer seinen Standort freigibt, und für Admins alle. Wer nur umzieht, löst keine Meldung „hat das Spiel verlassen“ aus.

**Vorab verbinden:** Fliegt man auf die Grenze einer Planetenzone zu (etwa 20 s vorher, mindestens 200 km davor), meldet sich das Spiel schon beim Server dahinter an. Der lässt einen herein, sobald das Schiff ankommt – der Wechsel selbst tauscht dann nur noch die fertige Verbindung. Dreht man ab, wird die Vorab-Verbindung wieder getrennt.

**Fällt ein Zonenserver aus:** Er schickt seine Welt laufend an den Hauptserver (alle paar Sekunden nur, was sich geändert hat; liegt dort in `<Welt>.rueckspiegel/<Partner>/`). Ist er 10 s lang weg (Absturz, Netz weg), spielt der Hauptserver seine Sternsysteme selbst weiter, mit dem Stand vom letzten Speichern des Zonenservers. Die Spieler dort verbinden sich von selbst neu und landen beim Hauptserver. Kommt der Zonenserver später wieder, legt er diese Systeme beiseite (`<Welt>.zone.verworfen/`), statt sie doppelt zu spielen.

**Für alle Server gemeinsam:** Der Chat geht an alle Spieler im Verbund, eine private Nachricht (`/msg`) findet den Empfänger auf jedem Server, und `/liste` zeigt auch, wer auf den anderen Servern spielt. Teams, Einladungen, Ränge, Sperren, Stummschaltungen und Anmeldungen gelten überall: Ändert man sie auf einem Server, übernehmen die anderen sie innerhalb einer Sekunde (wer gesperrt wird, fliegt überall raus). Das Konto zieht mit dem Spieler um; Geld für jemanden, der gerade woanders spielt (z. B. aus einem Frachthafen), landet dort, abbuchen geht erst wieder, wenn er zurück ist.

**Von selbst abgeben (Automatik):** Der Hauptserver misst laufend seine Last (Takt im Mittel über etwa 30 s, auf Wunsch auch die Bandbreite). Ist er 30 s lang ausgelastet, gibt er von selbst das fremde Sternsystem ab, das am meisten kostet (Spieler, Schiffe, Bauten) – ist in fremden Systemen nichts los, einen Planeten unseres Sonnensystems –, an den Partner mit der wenigsten Last; ist er danach 5 Minuten lang ruhig, holt er das System mit den wenigsten Spielern zurück. Zwischen zwei Wechseln liegen mindestens 2 Minuten (beim Zurückholen 10), damit nichts hin und her springt. Einstellbar in `verbund.txt`:

```text
automatisch: ja                # oder nein
takt-grenze: 35                # ms, darüber gilt er als ausgelastet (ein Takt hat 50 ms)
bandbreite-grenze: 40          # MB/s an alle Spieler zusammen (ohne: nur der Takt zählt)
auto-ruhe: 120                 # s zwischen zwei Wechseln, alle anderen Zeiten richten sich danach
```

In der Konsole zeigt `zone auto` die gemessene Last, `zone auto aus` / `an` schaltet die Automatik vorübergehend ab. `zone testlast <ms>` bremst zum Ausprobieren jeden Takt künstlich.

Geplant: statt ganzer Sternsysteme auch einzelne Planeten und zuletzt Würfelseiten abgeben.

## Server-Verwalter mit Dashboard im Browser

Das Dashboard bleibt erreichbar, auch wenn der Server gerade aus ist.

- **Status**: läuft/aus, Welt, Spielzeit, Spieler online, Abstürze; Starten, Stoppen, Neustarten.
- **Konsole**: die Ausgabe des Servers live, Befehle eingeben wie in der Konsole.
- **Spieler**: wer online ist und auf welchem Himmelskörper (Erde, Mars, Mond …) mit Breite, Länge und Höhe, Verwarnungen je Spieler (vom Spiel automatisch oder von Moderatoren), Sperren und Ränge.
- **Karte**: die Geländekarte eines Himmelskörpers (Norden oben, Raster 30°) mit allen Spielern darauf. Oben je ein Knopf für jeden Körper mit Spielern, daneben eine Liste mit allen anderen; „◎ Körper“ in der Spielertabelle springt zur Karte dieses Spielers. Die Karte rechnet der Server beim ersten Aufruf aus (ein paar Sekunden), danach bleibt sie bis zum nächsten Serverstart.
- **Welten**: alle Welten, neue anlegen, wechseln, löschen (gelöschte Welten landen im Ordner `welten-papierkorb`).
- **Sicherungen**: von Hand oder automatisch (Standard: alle 60 Minuten, die letzten 10 automatischen bleiben), zurückspielen.
- **Einstellungen**: Servername, Spiel-Port, Autostart, Neustart nach Absturz, Sicherungen, Dashboard-Zugriff und Passwort.

Wer den Server aufmacht, entscheidet, wer das Dashboard sieht. Beim ersten Start im Terminal fragt der Verwalter danach und man **muss ein Passwort vergeben** (mindestens 6 Zeichen, die Eingabe bleibt unsichtbar, zweimal eintippen):

```
  Wer soll das Dashboard öffnen dürfen?
    1) lokal       – nur dieser Rechner
    2) LAN         – alle Rechner im Heimnetz
    3) öffentlich  – übers Internet (Port 25610 am Router freigeben)
  Auswahl [1–3, Enter = 1]:
```

| Zugriff      | Wer kommt drauf              | Passwort                    |
| ------------ | ---------------------------- | --------------------------- |
| `lokal`      | nur dieser Rechner           | nötig                       |
| `lan`        | alle im Heimnetz             | nötig                       |
| `öffentlich` | alle, die den Port erreichen | nötig, dazu HTTPS empfohlen |

Bei „öffentlich“ fragt er noch, ob HTTPS an sein soll (Standard: ja; ohne eigenes Zertifikat erzeugt der Verwalter eines selbst, der Browser warnt dann einmal – „Erweitert → trotzdem öffnen“). Die Adresse beginnt dann mit `https://`; wer `http://` eintippt, wird umgeleitet. Die Felder „Zertifikat“ und „Schlüssel“ in den Einstellungen sind **Dateipfade** zu einer eigenen PEM-Datei (z. B. von Let's Encrypt) – leer lassen fürs selbst unterschriebene, dort gehört kein Passwort hinein. Passt der Pfad nicht, nimmt der Verwalter mit einer Warnung das selbst unterschriebene. HTTPS an/aus wirkt erst nach einem Neustart des Verwalters. Später ändern: `ExoGrid-Industry-Verwalter --einrichten` oder im Dashboard unter Einstellungen. Ohne Terminal (z. B. als Dienst) wird nichts gefragt; dann gibt man es auf der Befehlszeile an:

```bash
ExoGrid-Industry-Verwalter --zugriff lan --passwort geheim123
ExoGrid-Industry-Verwalter --zugriff öffentlich --passwort geheim123 --https
```

Diese Angaben merkt sich der Verwalter in `verwalter.json` (auch `--web-port`, `--kein-https`); nur für diesen Start gelten `--einrichten`, `--ordner` (Datenordner), `--server` (anderes Server-Programm) und `--kein-browser`. Ohne Passwort ist das Dashboard nur auf dem eigenen Rechner erreichbar. `--help` zeigt alles. Daten liegen unter `~/.local/share/voxel-planeten/server-verwalter` (Windows: `%APPDATA%\voxel-planeten\server-verwalter`) mit `welten/` und `sicherungen/`. Strg+C speichert die Welt, stoppt den Server und beendet den Verwalter (zweimal Strg+C: sofort). Ports: TCP 25610 fürs Dashboard, dazu wie oben TCP 25600 fürs Spiel.

Was übers Netz geht: Jeder Client erzeugt das Gelände selbst aus dem Seed. Der Server schickt nur veränderte Chunks (pro Region von 512 × 512 m, sobald man in die Nähe kommt), Blockänderungen, die Spielzeit und 20-mal pro Sekunde die Positionen der anderen. Die Bewegung rechnet jeder Client selbst; Blockänderungen prüft der Server (Reichweite, Grundgestein, Platz frei).

## Server in AMP (CubeCoders)

Für Hoster mit dem Panel AMP liegt im Ordner `amp/` eine fertige Vorlage für AMPs „Generic“-Modul (`exogrid.kvp`, `exogridconfig.json`, `exogridmetaconfig.json`, `exogridports.json`, `exogridupdates.json`). Damit kann man in AMP eine Instanz „ExoGrid Industry“ anlegen und muss nichts von Hand einrichten:

- **Aktualisieren** lädt das Server-Paket für Windows oder Linux vom Update-Server und entpackt es.
- **Einstellungen** in AMP: Weltordner, Servername, Spielerzahl, Teamgröße und für neue Welten Seed, Spielmodus, Schwierigkeit, Regel beim Tod, Welttyp und Startort. Port und IP gibt AMP vor (`--port`, `--ip`).
- **Konsole**: AMP erkennt, wann der Server bereit ist, wer beitritt, wer geht und was im Chat steht. Stoppen schickt `stop`, die Welt wird gespeichert.
- Ports: TCP 25600 fürs Spiel, UDP 25601 für die Suche im Heimnetz.

Einbinden: entweder die Dateien als Pull Request an das öffentliche Repo `CubeCoders/AMPTemplates` schicken (dann steht ExoGrid bei allen AMP-Nutzern in der Liste) oder in ein eigenes öffentliches Repo mit `manifest.json` legen und in AMP unter „Configuration Repositories“ eintragen.

Auch ohne AMP gilt: Der Server speichert beim Beenden per SIGTERM (Docker, systemd, Hosting-Panels) genauso wie mit Strg+C oder `stop`.
