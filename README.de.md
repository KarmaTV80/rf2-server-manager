# RF2 Server Manager

[English](README.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Français](README.fr.md) · **Deutsch** · [Português](README.pt.md)

**Download:** [neueste Version](https://github.com/KarmaTV80/rf2-server-manager/releases/latest)

**Projekt unterstützen:** [mit PayPal spenden](https://www.paypal.com/donate/?business=3T7ZTAXBQY3EN&no_recurring=0&item_name=Sostieni+Karma+TV%3A+progetti+e+canali+YouTube%2C+Instagram%2C+TikTok.+Support+my+projects+and+channels.+Grazie%21+Thanks%21&currency_code=EUR) – die App ist kostenlos, jede Spende hilft, sie aktuell zu halten.

---

Ein Windows-Programm, das einen RF2 Dedicated Server einrichtet und startet.
Es ist kein offizielles Produkt und steht in keiner Verbindung zu Studio 397 oder Motorsport Games.

Beim ersten Start erkennt die App die Sprache von Windows: Italienisch, Englisch, Spanisch, Französisch, Deutsch oder Portugiesisch. Andere Sprachen werden zu Englisch. Der Button mit der Flagge oben rechts ändert sie, und die App merkt sich deine Wahl.

## Voraussetzungen

- Windows 10 oder 11, 64 Bit. .NET ist bereits in der exe enthalten.
- Speicherplatz für den Server und die Inhalte.
- Microsoft Edge WebView2 Runtime, nur für den Browser im Workshop-Tab. Ohne ihn kannst du die Workshop-ID von Hand einfügen. Das Setup installiert es selbst, wenn es fehlt.

Der Dedicated Server und SteamCMD sind nicht enthalten: Die App kann sie mit der geführten Einrichtung von Valve und Steam herunterladen.

## Erster Start

1. Lade `RF2ServerManager-Setup-<Version>.exe` herunter und folge dem Setup: Es installiert das Programm für deinen Benutzer, ohne Administratorrechte, mit Symbol und Deinstallation. Wenn du nichts installieren möchtest, lade `RF2ServerManager.exe` herunter und starte sie: Es ist dasselbe Programm in einer einzigen Datei. Wenn du die einzelne Datei schon hattest, verschiebt die installierte Kopie beim ersten Start die alte in den Papierkorb; Einstellungen, Profile und Kalender bleiben.
2. Zeigt Windows „Der Computer wurde durch Windows geschützt“, wähle **Weitere Informationen** und dann **Trotzdem ausführen**. Die Meldung erscheint, weil die exe keine digitale Signatur hat.
3. Wähle in der geführten Einrichtung die Ordner von SteamCMD und vom Server, oder lass die App sie herunterladen.
4. Starte den Server einmal: Er legt seine Konfigurationsdateien an. Fragt Windows nach der Firewall-Erlaubnis, wähle **Zulassen**.

## Automatisches Speichern und Schritt-für-Schritt-Führung

In den Schritten gibt es keine Speichern-Schaltflächen: Jede Änderung wird von selbst in der App gespeichert, und beim erneuten Öffnen findest du alles wie zuvor. Der Server erhält alles, wenn du **Server starten** drückst; wer die Serverdateien sofort aktualisiert haben möchte, nutzt **Jetzt auf den Server schreiben** in der Leiste unten. Dieselbe Leiste sagt, was dem Schritt fehlt, und führt zum vorherigen oder nächsten. Im Menü links markiert ein grüner Punkt mit ✓ die vollständigen Schritte, ein oranger mit ! die, denen etwas fehlt.

Es gibt neun Schritte in drei Gruppen. **Nur einmal**: 1. Dein Server und 2. Netzwerk und Ports. **Für jedes Event**: 3. Autos und Strecken, 4. Event und Rennen, 5. Sessions und Wetter, 6. Regeln (mit der Schnellwahl Einfach und Realistisch) und 7. Extras, optional. **Auf der Strecke**: 8. Übersicht und Start zeigt für jeden Schritt, ob er in Ordnung ist oder was fehlt, und von dort startest du den Server, speicherst das Event oder planst es im Kalender; 9. Live enthält die Bedienelemente bei laufendem Server. Ganz oben im Menü ist **Start**, die Seite, mit der sich die App öffnet: **Neues Event** führt dich durch die Schritte, **Event fortsetzen** lädt ein gespeichertes Event und bringt dich zur Übersicht, und darunter ist der Kalender.

**Schnelles Event**, ebenfalls unter Start, bereitet ein startbereites Event vor: Es wählt zufällig ein Auto und eine Strecke unter den installierten und für Freunde herunterladbaren, die Uhrzeit, das Wetter und die Dauer, mit den Regeln Einfach. Du siehst es, bevor es erstellt wird: Du kannst ein anderes verlangen, das Auto oder die Strecke behalten oder einen Inhalt von den Vorschlägen ausschließen. **Erstellen und zur Übersicht** bereitet es in etwa einer Minute vor, bei gestopptem Server. Jedes schnelle Event ersetzt das vorige, außer du hast es gespeichert. Wenn du mit der Maus über eine Schaltfläche fährst, erscheint eine kurze Erklärung.

## Updates

Beim Start prüft die App auf GitHub, ob es eine neue Version gibt. Wenn ja, erscheint unten im linken Menü das Feld **Jetzt aktualisieren**. Die App lädt sie herunter, prüft ihren SHA-256-Fingerabdruck und öffnet sich selbst neu; ein laufender Server bleibt an. Unter der Versionsnummer prüft **Nach Updates suchen** noch einmal von Hand. Kann in den Ordner der App nicht geschrieben werden (zum Beispiel unter Programme), lade die neue Version von der [Versionsseite](https://github.com/KarmaTV80/rf2-server-manager/releases) herunter.

## Inhalte, die du schon im Spiel hast

Du musst sie weder neu herunterladen noch von Hand kopieren. Die App findet den Spielordner selbst, du kannst ihn aber auch in Schritt 1. Dein Server wählen. Drücke in Schritt 3. Autos und Strecken auf **Aus dem Spiel hinzufügen**, wähle Autos und Strecken und drücke **Auf den Server kopieren**. Das Spiel wird nur gelesen.

In der **Bibliothek** zeigt jeder Inhalt seinen Zustand: *Bereit*, *Zu installieren* oder *Paket fehlt*, wenn Freunde ihn nicht herunterladen können. Der Button in der Zeile tut das Richtige: Er installiert, kopiert das Paket aus dem Spiel oder öffnet den Workshop mit der Suche nach diesem Inhalt. Autos und Strecken des Events wählst du in Schritt 4. Event und Rennen mit **Neues Event erstellen**.

Ab Version 1.1.2 zeigt jede Zeile auch die Version, den belegten Speicher und die Events, die den Inhalt verwenden. Erscheint im Workshop ein Update oder hat das Spiel eine neuere Version, wechselt der Inhalt zu *Zu aktualisieren*, und der Button **Aktualisieren** lädt es herunter und installiert es. Ein kostenloser Inhalt, der ohne Paket installiert ist, wird mit **Paket neu erstellen** repariert: Die App baut aus den installierten Dateien ein identisches Paket; kostenpflichtige Inhalte bleiben *Kostenpflichtig*, weil jeder Fahrer sie gekauft haben muss. **Entfernen** nimmt die angekreuzten Inhalte weg und warnt, wenn ein Event sie verwendet; **Speicher freigeben** listet Kopien der Downloads, Pakete überholter Versionen und Duplikate auf und verschiebt sie in den Papierkorb.

Inhalte, die im Spiel ohne `.rfcmp`-Paket installiert sind (zum Beispiel auf einer Website gekauft), stehen am Ende der Listen: Von ihnen wird die Installation auf den Server kopiert, und beitreten können nur Fahrer, die sie schon haben, in derselben Version.

Gekaufte offizielle DLCs funktionieren auf dem Server: Die App kopiert selbst die Freischaltdatei, die das Spiel vorbereitet (`ServerUnlock.bin`). Updates der Inhalte werden ebenfalls selbst angewendet.

## Mit anderen spielen

Leite am Router auf die IP des PCs weiter:

| Port | Protokoll | Zweck |
|---|---|---|
| 54297 | TCP und UDP | Simulation |
| 64297 | TCP | Herunterladen der Dateien durch die Clients |
| 64299 | UDP | Steam: Ohne ihn erscheint der Server nicht in der Liste des Spiels |

UDP 64298 ist nicht nötig: Der Server öffnet ihn nie (am echten Server gemessen).

**Öffne niemals die Ports 5397 und 5398**: Sie steuern den Server und das Spiel. Setze immer ein Beitrittspasswort und ein Admin-Passwort, die sich unterscheiden. Der Button **Netzwerk und Ports prüfen** in Schritt 2. Netzwerk und Ports hilft dir bei der Prüfung: Sie läuft auf deinem PC, erst ein Test über eine andere Verbindung bestätigt also, dass die Ports offen sind.

**Auto außerhalb des Events.** Wenn ein Fahrer mit einem Auto beitritt, das das Event nicht enthält (das passiert mit Liga-Lackierungspaketen, wenn die Fahrzeugklasse dieselbe ist), lässt ihn der Server Training und Qualifying fahren und schließt ihn beim Rennstart aus. Ab Version 1.1.1 bemerkt die App das: Sie warnt den Fahrer im Chat und zeigt ihn unter Live an, damit er den Server verlassen, ein Auto des Events wählen und rechtzeitig zurückkommen kann.

### CGNAT, doppelter Router und VPN

Wenn dein Anbieter CGNAT nutzt (eine öffentliche IP für mehrere Kunden), bringt Portfreigabe am Router nichts: Freunde erreichen den Server nicht. Ab Version 1.0.7 meldet **Netzwerk und Ports prüfen**, wenn es auf dem Weg ins Internet eine CGNAT-Adresse findet. Du kannst auch die WAN-IP auf der Seite deines Routers mit der öffentlichen IP in der App vergleichen: Sind sie verschieden, bist du hinter CGNAT oder hinter einem zweiten Router. Frag dann deinen Anbieter nach einer öffentlichen IP oder gib die Ports auf beiden Routern frei. VPN-Lösungen (Hamachi, ZeroTier und ähnliche) werden von der App nicht unterstützt.

## Server auf demselben PC wie das Spiel

Ein eigener PC ist ideal, aber viele haben nur einen, und die App ist auch für diesen Fall gemacht:

- Der dedizierte Server ist ein eigenes Programm: Die App installiert ihn mit SteamCMD in einem eigenen Ordner. Auch das Spiel enthält einen dedizierten Server, aber ab Version 1.0.11 lehnt die App den Ordner des Spiels ab, damit sie es nicht verändern kann.
- Spiel und Server nutzen beide Port 5397 für ihre Weboberfläche: Ist der Server noch auf 5397, legt ihn die App vor jedem Start auf 5398, damit sie nicht denselben Port nutzen.
- Den Server zu starten, während das Spiel lädt, bremst beide: Mit **Zuerst das Spiel starten** wartet die App, bis das Spiel im Menü ist, und startet dann den Server selbst.
- Für große Events ist ein eigener PC trotzdem besser: Der Server nimmt dem Spiel keine Ressourcen weg.

## Pakete und kostenpflichtige DLC

- Freunde laden Autos, Strecken und Events nur aus dem Ordner `Packages` des Servers: Jede `.rfcmp` und `.rfmod` muss dort liegen, sonst bekommen sie beim Beitreten einen Fehler. Die Bibliothek markiert, was fehlt (*Paket fehlt*), und kann es aus dem Spiel kopieren; mit der App erstellte Events legen ihre `.rfmod` selbst dort ab.
- Offizielle kostenpflichtige DLC öffnet der Server nur mit `ServerUnlock.bin`, die das Spiel in seinem Ordner `UserData` für deine Inhalte erstellt. Die App kopiert sie vor dem Installieren von Inhalten und vor jedem Start in den Ordner `UserData` des Servers. Läuft der Server auf einem anderen PC, kopiere die Datei selbst, und erneut nach dem Kauf neuer DLC.

## Anti-Cheat

In Schritt 7. Extras kann die App Fahrer mit unmöglichen Runden oder Geschwindigkeiten und Sprünge von einem Punkt der Strecke zum anderen melden; dabei vergleicht sie jeden Fahrer mit den anderen derselben Klasse. Sie trennt niemanden: Sie warnt und schreibt alles ins Verdachtsprotokoll (`sospetti.log`), dann entscheidet, wer den Server betreibt. Der Server sieht nicht in die PCs der Fahrer, er findet also die Auswirkungen von Cheats, nicht die Programme.

## Wo die Daten liegen

- Einstellungen und Protokoll: `%AppData%\RF2ServerManager`
- Passwörter: nur in den Konfigurationsdateien des Servers, der sie im Klartext speichert. Sie landen nicht in den Profilen.

## Ein Problem melden

Nutze **Melden** oben rechts in der App oder **Info → Problem melden** (ab Version 1.0.6). Die App zeigt das Protokoll, nachdem sie die erkannten Daten ausgeblendet hat (Windows-Benutzername, Fahrernamen, Steam-IDs, öffentliche IP-Adressen und Chatnachrichten). Lies es vor dem Teilen, denn etwas kann übersehen worden sein. Die App speichert es als Textdatei und öffnet auf GitHub das [Meldeformular](https://github.com/KarmaTV80/rf2-server-manager/issues/new?template=segnalazione.yml): Beschreibe, was passiert ist, und hänge die Datei an. Meldungen sind öffentlich und brauchen ein kostenloses GitHub-Konto. Der Button **Protokollordner öffnen** ist in Schritt 1. Dein Server.

## Bekannte Grenzen

- Das Erstellen von Mods und das Installieren von Paketen steuern MAS2 und ModMgr im Hintergrund, mit versteckten Fenstern: Den Fortschritt liest du im Protokoll der App. Mit „Sitzung sofort starten“ startet auch das Serverfenster minimiert: Du öffnest es über die Windows-Taskleiste wieder. Ein Update dieser Werkzeuge kann eine Anpassung der App erfordern.
- Kostenpflichtige Inhalte und aus dem Workshop kopierte Pakete lassen sich eventuell nicht installieren: Die App zeigt den Fehler an und räumt die Dateien auf.
- Training 2 hat in der Serverkonfiguration keine eigene Uhrzeit und Dauer.

## Nutzungsbedingungen

Kostenlos, auch für Meisterschaften und Ligen. Es ist nicht erlaubt, das Programm zu verändern, zu dekompilieren, weiterzuverkaufen oder von anderen Seiten aus zu verbreiten: Teile nur den offiziellen Link. Vollständiger Text in `LICENSE.txt` und im Fenster **Info** der App.

Komponenten von Drittanbietern: FlaUI und Newtonsoft.Json (MIT-Lizenz), Microsoft WebView2 SDK (Microsoft-Lizenz), .NET (MIT-Lizenz), Schriften Saira Extra Condensed und Barlow (SIL Open Font License, Texte in `Licenze\`).
