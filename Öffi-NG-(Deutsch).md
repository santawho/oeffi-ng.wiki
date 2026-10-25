![Öffi NG Logo](images/ic_oeffi_ng_logo.svg)
Dies ist eine erweiterte Version der Android-App *Öffi -- Der König des Fahrplandschungels* (
siehe <https://oeffi.schildbach.de/> und <https://gitlab.com/oeffi/oeffi>) von Andreas Schildbach,
die unten genannte Änderungen enthält.

## Diskussion

Es gibt eine öffentliche Matrix Gruppe unter https://matrix.to/#/#oeffi-ng:matrix.org .
Und natürlich kannst Du Issues im Github Repository erstellen.

## Ausschlussklausel

Der aktuelle Stand dieses Projekts ist "_fortlaufende Beta_". Das bedeutet:
Sei vorbereitet auf unerwartete Ergebnisse und Verhalten und häufige Updates.

Ich habe die Änderung im Vergleich zur **Original-_Öffi_-App** für meinen eigenen persönlichen Gebrauch gemacht.
Sie basieren auf meinen eigenen persönlichen Anforderungen bei der Nutzung öffentlicher Verkehrsmittel.
Andere Nutzer können andere Anforderungen haben, die mir nicht bewusst sind.
Weiterhin ist meine Zeit, diese App zu erstellen begrenzt, hauptsächlich auf Schlechtwetterzeiten.
Zeiten guten Wetters sind dem "Feldtest" der App vorbehalten.
Infolgedessen sind alle Features und das User-Interface-Design als voreingenommen zu betrachten.
Es bleibt dir frei, weiterhin die **Original-_Öffi_-App** zu verwenden, wenn diese Version nicht zu deinen Bedürfnissen passt.

Bis zu weiteren Entscheidungen wird diese App-Version **nicht in irgendwelchen Stores veröffentlicht**,
wie zum Beispiel dem _Google Play Store_ oder _F-Droid_.

## Download, Installation, Update

Ein einfacher Weg, _Öffi NG_ herunter zu laden, zu installieren und periodisch auf Updates zu prüfen,
ist die Verwendung von [Obtainium (hole es von hier)](https://obtainium.imranr.dev/).
Obtainium ist ähnlich einem alternativen App-Store.
Alternativ, falls Du Obtainium nicht installieren und ihm trauen möchtest, kannst Du Öffi NG manuell
installieren und danach die App selbst periodisch auf Updates prüfen und dich durch den Update-Prozess
führen lassen.

[![Hol es auf Obtainium](https://raw.githubusercontent.com/ImranR98/Obtainium/main/assets/graphics/badge_obtainium.png)](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22de.santawho.oeffi_ng%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2Fsantawho%2Foeffi-ng%22%2C%22author%22%3A%22santawho%22%2C%22name%22%3A%22Oeffi%20NG%22%2C%22preferredApkIndex%22%3A0%2C%22additionalSettings%22%3A%22%7B%5C%22includePrereleases%5C%22%3Afalse%2C%5C%22fallbackToOlderReleases%5C%22%3Atrue%2C%5C%22filterReleaseTitlesByRegEx%5C%22%3A%5C%22%5C%22%2C%5C%22filterReleaseNotesByRegEx%5C%22%3A%5C%22%5C%22%2C%5C%22verifyLatestTag%5C%22%3Afalse%2C%5C%22sortMethodChoice%5C%22%3A%5C%22date%5C%22%2C%5C%22useLatestAssetDateAsReleaseDate%5C%22%3Afalse%2C%5C%22releaseTitleAsVersion%5C%22%3Afalse%2C%5C%22trackOnly%5C%22%3Afalse%2C%5C%22versionExtractionRegEx%5C%22%3A%5C%22v(.*)%5C%22%2C%5C%22matchGroupToUse%5C%22%3A%5C%22%241-ng%5C%22%2C%5C%22versionDetection%5C%22%3Afalse%2C%5C%22releaseDateAsVersion%5C%22%3Afalse%2C%5C%22useVersionCodeAsOSVersion%5C%22%3Afalse%2C%5C%22apkFilterRegEx%5C%22%3A%5C%22%5C%22%2C%5C%22invertAPKFilter%5C%22%3Afalse%2C%5C%22autoApkFilterByArch%5C%22%3Atrue%2C%5C%22appName%5C%22%3A%5C%22%5C%22%2C%5C%22appAuthor%5C%22%3A%5C%22%5C%22%2C%5C%22shizukuPretendToBeGooglePlay%5C%22%3Afalse%2C%5C%22allowInsecure%5C%22%3Afalse%2C%5C%22exemptFromBackgroundUpdates%5C%22%3Afalse%2C%5C%22skipUpdateNotifications%5C%22%3Afalse%2C%5C%22about%5C%22%3A%5C%22%5C%22%2C%5C%22refreshBeforeDownload%5C%22%3Afalse%7D%22%2C%22overrideSource%22%3A%22GitHub%22%7D)

### Erstmalige Installation

1. Öffne diese Seite auf deinem Handy.
2. Lade die APK Datei herunter durch [Klicke auf diesen Link](https://github.com/santawho/oeffi-ng/releases/latest/download/oeffi-ng.apk).
3. Öffne die heruntergeladene Datei um sie zum ersten Mal zu installieren. Folge den Anweisungen und akzeptiere das Risiko.

### Update

1. Starte die App Wenn eine neue Version verfügbar ist, wirst du gefragt, ob du die neue APK Datei herunterladen und installieren möchtest.
2. Die App kann sich selbst updaten, benötigt dafür aber entsprechende Rechte.
   Wenn du das akzeptierst, klicke auf "herunterladen und installieren" um fortzufahren. Folge den Anweisungen und akzeptiere das Risiko.
3. Wenn du der App nicht vertraust, klicke auf "Herunterladen zur händischen Installation" um mit dem Download in deinem Web-Browser fortzufahren.
   Öffne die heruntergeladene Datei um das Update durchzuführen. Folge den Anweisungen und akzeptiere das Risiko.

## Änderungen gegenüber Öffi

Änderungen in dieser App gegenüber <https://oeffi.schildbach.de/changelog_de.html>

- **Zusätzlicher Provider "Deutsche Bahn Web)"** verwendet einen weiteren API-Endpunkt. Dieser
  scheint aktuell ein paar vorteilhafte Unterschiede zu Movas zu haben.
- Früherer Provider "Deutsche Bahn" heißt jetzt "Deutsche Bahn (HAFAS)", funktioniert aber nicht
  mehr, weil der API-Endpunkt abgeschaltet wurde. (Derzeit zur Entwicklung noch enthalten).
- Der neue Provider "Deutsche Bahn" (mit dem neuen API-Endpunkt) heißt jetzt "Deutsche Bahn (Movas)"
- Unter dem Namen **"Deutsche Bahn" ist ein Meta-Provider**, der einen der "Deutsche Bahn (xxx)"
  Provider verwendet, derzeit den "Deutsche Bahn (Web)". Der aus dem Standard-Release von Öffi
  bekannte Provider "Deutsche Bahn" ist unter "**Deutsche Bahn (2)**" in Öffi NG verfügbar, hier
  auch in der Variante "Regional".
- **neue Netzwerk-Provider "Deutsche Bahn Regional (xxx)"** mit Optimierungen zur Nutzung des
  Regionalverkehrs. Gibt es für alle 3 API-Varianten.
- **bei "DB Regional" ist der Fernverkehr per Voreinstellung nicht aktiv**, kann aber hinzugewählt
  werden. Damit kommen automatisch Verbindungen für das **Deutschland-Ticket**.
- **neue Netzwerk-Provider "Deutschland-Ticket"** ist ein Alias für "DB Regional". Zudem wird hier
  eine neue Suchfunktion der DB verwendet. Bei der ersten Installation der Anwendung wird nun nicht
  mehr gefragt, welcher Provider verwendet werden soll, sondern es wird dieser automatisch
  verwendet.
- die bisherigen **Provider "Deutsche Bahn (xxx)"** sind wie gehabt verfügbar
  und haben den **Fokus** weiterhin auf **Fernverkehr**.
- Ein paar **Korrekturen** am Provider "Deutsche Bahn (Movas)".
- bei "DB Regional (HAFAS)" (wenn der grundsätzlich noch funktionieren würde) werden Regionalbahnen
  mit Liniennummer und nicht wie bisher (oder jetzt weiterhin bei "DB Fern") mit Fahrtnummern
  angezeigt, so wie es auch in anderen Anzeigen z.B. am Bahnsteig gemacht wird. Bei den neuen
  Varianten (Movas und Web) ist dies auch bei der Fernverkehrsvariante der Fall.
- bei HAFAS-basierten Providern (u.a. "DB Regional (HAFAS)", wenn der grundsätzlich noch
  funktionieren würde) **werden die textuellen Zusatzinfos (wieder?) angezeigt**. Das ist ggf. mal durch
  einen API-Change verloren gegangen.
- bei HAFAS-basierten Providern können die vom **Netzwerk gelieferten Linienfarben** verwenden werden.
- Option zur **Fahrradmitnahme** zu den HAFAS-basierten Providern hinzugefügt
- Es werden **alle Zusatzinfos angezeigt**.
- Die **Texte werden formatiert**, z.B. mit Überschriften
- Die **Sprache der Texte** (Störungsmeldungen etc.) bei HAFAS-basierten Providern wird gemäß der
  Einstellung der App geladen, d.h. Deutsch bei deutschen Geräten und sonst Englisch als Default wie
  bisher. Bei den neuen "**Deutsche Bahn**" Providern werden sogar **mehr Sprachen** unterstützt.
- **Links zu den Zusatzinfos sind klickbar** und öffnen die Seite im Browser
- **URLs innerhalb der Zusatzinfos sind klickbar** und öffnen die Seite im Browser
- **Telefonnummern (AST, Rufbus) innerhalb der Zusatzinfos sind klickbar** und öffnen die Telefon-App
- Die **Zusatzinfos werden standardmäßig verkürzt angezeigt**, um Platz zu sparen,
  können aber **durch einen Klick aufgeklappt werden**.
- In den Popup-Menüs zu **Stationen** gibt es den Punkt "**Infoseite öffnen**", falls der Provider einen
  Link bereitstellt. Damit wird im Web-Browser weitere Information über den Bahnhof angezeigt.
  Bisher nur bei "Deutsche Bahn (Web und Movas)".
- Neuer Produkttyp "**Ersatzverkehr**" (Zug ersetzt durch Bus), angezeigt durch eigenständige Farbe.
  Bisher verfügbar bei "Deutsche Bahn (Web und Movas)".
- Neuer Produkttyp "**Fernbus**".
  Bisher verfügbar bei "Transitous".
- Sowohl in der Trip-Details-Ansicht, als auch in der Abfahrtsliste, kann man auf die **Liniennummer
  klicken**. Damit wird der **gesamte Zuglauf angezeigt** (a.k.a. Journey-Anzeige), sofern der Provider
  dies unterstützt. Dies basiert auf einer Erweiterung der Public-Transport-Enabler-Library.
  Bisher implementiert bei "Deutsche Bahn (Web und Movas)" und Non-Legacy-HAFAS-basierten Providern.
  Die Implementierung für EFA-basierte Provider sollte noch ausführlich getestet werden, weil die
  API-Varianten im Feld sehr unterschiedlich sind.
- In der Public-Transport-Enabler-Library gibt es eine neue Funktion zum **erneuten Laden eines zuvor
  gefundenen Trips**, wodurch die aktuellen Echtzeitdaten geladen werden. Diese Funktion wird in Öffi
  verwendet beim **Öffnen eines Trips aus der Such-Historie**, wodurch dieser mit aktuellen Daten gezeigt wird.
  Dies ist momentan implementiert bei "Deutsche Bahn (Web und Movas)" und Non-Legacy-HAFAS-basierten Providern.
- In der **Trip-Übersicht** ist nun der **Reload-Button** voll wirksam.
- Dort wo es einen Action-Button zum Neuladen der angezeigten Daten gibt, wird nun auch das
  **Neuladen durch Herunterziehen (Swipe To Refresh)** ausgelöst.
- Im Bereich "Verbindungen" in den Einstellungen gibt es eine zusätzliche Option zum **Reisen mit Fahrrad**.
  Dadurch werden zusätzliche Informationen angezeigt, die nützlich sind, wenn man ein Fahrrad mitnehmen möchte. 
- In der **Trip-Übersicht** werden nun zusätzlich **relative (verbleibende) Zeiten**
  und die **Gleise** für den Fahrtantritt angezeigt.
- In der Trip-Übersicht wird eine zusätzliche **Zeitlinie in blau** angezeigt, wenn mit einer anderen
  Zeit als der aktuellen gesucht wurde. Weiterhin werden die Zeitangaben an den Linien teils am
  rechten Rand eingeblendet, um die Überdeckung mit den Verbindungen zu vermeiden.
- In der **Trip-Übersicht** wird die **Fahrtdauer** pro Trip oben angezeigt.
- In der **Trip-Übersicht** wird der (geringste verfügbare) **Fahrpreis** pro Trip oben angezeigt.
- In der **Trip-Übersicht** werden für jede Verbindung Symbole angezeigt, die zeigen, ob die Reise
  in allen Abschnitten entweder **barrierefrei** ist oder ein **Fahrrad mitgenommen** werden kann.
  Die Symbole werden jedoch nur gezeigt, wenn in den Einstellungen der entsprechende Reisemodus
  aktiviert wurde.
- Die Verwendung von **netzwerk-spezifischen Linienfarben** in der Trip-Übersicht kann
  in den Einstellungen abgeschaltet werden. Dadurch ergibt sich eine einheitliche Darstellung
  in allen Netzen.
- In den Einstellungen für die Verbindungssuche gibt es einen neuen Parameter für die
  **maximale Laufwege-Distanz**.
- In der Trip-Details-Ansicht wird die **Dauer der Fahrtabschnitte** angezeigt.
- In der Trip-Details-Ansicht werden für jeden Verbindungsabschnitt Symbole angezeigt, die zeigen,
  ob der Abschnitt **barrierefrei** ist oder ein **Fahrrad mitgenommen** werden kann.
  Die Symbole werden jedoch nur gezeigt, wenn in den Einstellungen der entsprechende Reisemodus
  aktiviert wurde.
- In der Trip-Details-Ansicht gibt es für jeden Übergang eine **textuelle Anschlussbewertung**. Dadurch
  muss der Nutzer nicht selbst die vielen Zeiten rechnerisch in Beziehung setzen.
  Sofern vorhanden wird informiert, dass der **Umstieg am gleichen Bahnsteig** stattfindet.
  Die Symbole für Fußwege zeigen die **erforderliche "Geschwindigkeit"** (gehen, stehen und warten,
  rennen, sprinten)
- In der Trip-Details-Ansicht werden **abgestufte Hintergrundfarben** verwendet, um Fahrten und
  Übergänge sowie den zeitlich aktuellen Abschnitt hervorzuheben.
- In der Trip-Details-Ansicht wird die **verbleibende Restzeit** des aktuellen Abschnitts angezeigt.
- Wenn man in der Trip-Details-Ansicht auf die verbleibende Restzeit klickt, wird in großen
  Buchstaben (für Halb-Blinde lesbar) die **nächste Navigationsanweisung** angezeigt.
- In Trip-Details werden **geänderte Gleise** hervor gehoben.
- Bei Umstiegen mit Wechsel der Haltestelle wird in den Trip-Details beim **Klicken des Karten-Symbols**
  nun direkt die interne Karte geöffnet und auf den relevanten Bereich gezoomt. Das Kontextmenü
  zum Öffnen der externen oder auch internen Karte öffnet sich durch langes Halten des Symbols.
- In Trip-Details werden die **Ortsnamen angezeigt**, wenn ein Bus über verschiedene Orte fährt.
- In der **Perlenschnur** in Trip-Details wird der aktuelle Ort hervorgehoben.
- In der Liste der früheren Verbindungsanfragen wird auch die **Via-Station gespeichert**.
- Einträge in der Liste der **früheren Verbindungsanfragen** können gelöscht oder als Favorit markiert werden,
  indem sie nach links oder rechts **gewischt werden**.
- Beim **Löschen aller Einträge** der Liste der früheren Verbindungsanfragen kann der Nutzer **entscheiden**,
  ob wirklich alle oder **nur nicht-favorisierte Einträge** gelöscht werden sollen.
- Im Kontextmenü der Stationen in der Trip-Details-Ansicht gibt es den neuen Punkt
  "**Verbindung über hier**".
- Die **Liste der Tarife** in der Trip-Details-Ansicht kann ein- und ausgeschaltet werden.
- Fix: **Gehzeiten** für den **Provider VRS** werden jetzt **korrekt** behandelt.
- Der **Produktfilter** wird **pro Netzwerk** gespeichert. Dieser wird nun **auch bei der Verbindungssuche**
  geladen und gespeichert. **Auch bei** Abfahrtsanzeige einer **einzelnen Station** wird er berücksichtigt.
- neue Option in der Verbindungssuche für **Direkt-Verbindungen** (ohne Umsteigen)
- **Launcher Verknüpfungen** können nun pro Station nicht nur zur Verbindungssuche dorthin erstellt
  werden, sondern auch **zum Anzeigen der Abfahrten**.
- Im **Hauptmenü** gibt es den zusätzlichen Punkt "**Haltestellen-Favoriten**". Damit öffnen sich diese,
  ohne dass man durch die Suche und Anzeige der nahegelegenen Haltestelle gehen muss.
- In der Anzeige der nahegelegenen Haltestellen muss zum **Wechsel zu den Favoriten** nicht mehr das
  Menü mit nur einem Menüpunkt geöffnet werden.
- Die **Suchfunktion** in der Anzeige der **nahegelegenen Haltestellen** wurde geändert, so dass hier
  nun lokal nach der Eingabe gefiltert wird, wobei nicht nur nach Haltestellennamen gesucht werden kann,
  sondern auch nach Linienbezeichnungen, z.B. "U1"
- Man kann bei der Suche nach nahegelegenen Haltestellen das **Zentrum durch direkte Suche**
  oder **auf der Karte festlegen**.
- In den Abfahrtstafeln werden die **Stationsnamen nicht mehr verkürzt**, wenn sie zu lang für das
  Anzeigefeld sind, sondern werden in weiteren Zeilen fortgesetzt.
- Diese Version zeigt nun die **Steigangaben in den Abfahrtstafeln** an.
- In der Auswahl der Favoriten gibt es jetzt die Möglichkeit, einen **neuen Favoriten anzulegen**. und
  dafür nach einer Station zu suchen.
- Auch **Adressen** können jetzt **als Favorit** gespeichert werden.
- Man kann **Haltestellen-Favoriten einen Namen geben**, nach welchem auch gesucht werden kann. 
- In der Anzeige der **Abfahrten einer Haltestelle** gibt es die neuen Buttons "**Lade frühere**"
  und "**Lade spätere**", um frühere bzw. spätere Abfahrten hinzuzufügen.
- In der Anzeige der **Abfahrten einer Haltestelle** werden entfallende Halte nun angezeigt, und zwar
  durchgestrichen. Diese Halte können durch einen Button ausgeblendet werden.
- In der Anzeige der **Abfahrten einer Haltestelle** können nun die äquivalenten Haltestellen ausgewählt werden.
  So können z.B. auch die Abfahrten von Bussen an einem Bahnhalt sichtbar gemacht werden.
- Von der Anzeige der **Abfahrten einer Haltestelle** kann man nun durch einen neuen **"Radar"-Button**
  zu den nahegelegenen Abfahrten wechseln, wodurch auch Abfahrten in der Nachbarschaft der ursprünglichen
  Haltestelle sichtbar werden.
- Beim Öffnen der Anzeige der **Abfahrten einer Haltestelle** aus der Trip-Details-Ansicht werden
  nun die Abfahrten angezeigt, **die nach der Zeit der Ankunft stattfinden**
  statt denen zur Zeit der Abfrage ("jetzt").
- In der Anzeige der Abfahrten, werden die Ortsnamen bei Zielen angezeigt, die außerhalb des Abfahrtsortes liegen.
- Es können nicht nur die Abfahrten angezeigt werden, sondern auch die **Ankünfte an einer Haltestelle**.
- In der Trip-Details-Ansicht gibt es zusätzlich den Menüpunkt zum Anzeigen **nahegelegener Abfahrten**.
- Bei der **Suche nach Haltestellen** bzw. Orten wird nun eine **Filteroption** angeboten, so dass man die
  gefundenen Treffer nach Haltestellen, Adressen oder POIs filtern kann. Allerdings muss dies vom Anbieter
  unterstützt werden (z.B. ist bei DB-Web bisher nicht vollständig bekannt, wie der Parameter übergeben werden kann)
- Neue Funktion: **Schnelle Ortswahl**:
    - Bei der Verbindungssuche gibt es eine neue Funktion, um **Start und Ziel** und ggf. Via **noch schneller** zu wählen.
    - Die Funktion kann in den **User Interface Einstellungen** aktiviert werden.
    - Das Eingabeelement zeigt die **zuletzt verwendeten Orte**.
    - **Durch Ziehen von Start nach Ziel** werden die Orte gewählt und die Suche gestartet.
- Neue Funktion: **Ermittlung alternativer Verbindung**:
    - In der Übersicht der gefundenen Verbindungen gibt es, sofern vom Netzwerkanbieter unterstützt,
      einen neuen **Button "Suche Plus"**. Der Button kann verwendet werden, wenn er sichtbar und nicht
      grau ist. Es wird dann jeweils eine Suche durchgeführt. Ist der Button danach wieder aktiv, so
      kann eine weitere Suchstufe damit ausgelöst werden.
    - In jeder **Suchstufe** werden weitere Verbindungen ermittelt. Neu gefundene Verbindungen werden
      zur Unterscheidung **mit einer Farbe hinterlegt**. Die vom Netzwerk vorgeschlagenen werden **rot**
      hinterlegt, frühere und spätere Verbindungen **grau**.
    - In den ersten Stufen wird nach **alternativen Zubringern** zum ersten Umstieg gesucht. Dadurch
      werden Verbindungen gesucht, bei denen man zur gleichen Zeit ankommt, aber früher losfährt.
      Die Wartezeit wird dadurch vom Startbahnhof zum ersten Umstieg verschoben. Dadurch wird der
      Anschluss besser erreicht. Diese Verbindungen sind **grün hinterlegt**.
    - In weiteren Stufen werden Verbindungen mit **längeren Umsteigezeiten** (bis derzeit maximal 30
      Minuten) gesucht. Dadurch werden neue, bisher nicht sichtbare, Verbindungsvarianten gefunden.
      Diese Verbindungen sind **blau hinterlegt**.
    - Weitere Verbesserungen des Algorithmus können zukünftig implementiert werden.
- Neue Anwendungsfunktion "**Navigator**" :
    - eine **Verbindung** kann **zur Navigation** verwendet werden. Dazu gibt es in den Verbindungsdetails
      einen neuen Button, der die Navigation für die Verbindung startet.
    - es können **mehrere Verbindung gleichzeitig** in eigenen Navigations-"Fenstern" geöffnet werden.
      Über den Task-Wechsler von Android kann zwischen diesen gewechselt werden.
    - Der Navigator sieht aus **wie eine Trip-Details-Anzeige**, jedoch mit roter Aktionsleiste,
      **ist aber interaktiv**.
    - Es gibt dort einen **Refresh-Button**, mit dem die Fahrtabschnitte neu vom Netzwerk geladen und
      dadurch aktualisiert werden.
    - Außerdem erfolgt der **Refresh automatisch**, wobei die Frequenz von der Nähe zur nächsten Aktion
      abhängt. So werden insbesondere kurzfristige Gleiswechsel kurz vor dem Umsteigen erkannt.
    - Im Menü an den Namen einer jedem durchfahrenen Station gibt es einen neuen Menüpunkt
      "**Alternative Verbindung von hier**". Damit wird eine neue Trip-Suche geöffnet von dieser Station
      mit der dort erwarteten Ankunftszeit. In der Regel wird der schon geplante Zug erneut gefunden
      und mit einem roten Rahmen markiert. Man kann nun die neuen Verbindungsvorschläge untersuchen
      und ggf. eine weitere Navigation auf der alternativen Route starten. Es sind dann 2
      Navigator-Fenster geöffnet und man kann dasjenige später schließen, auf dessen Route man
      definitiv nicht mehr fährt.
    - Der Navigator wird auch auf dem **Sperrbildschirm** angezeigt. (Berechtigung erteilen!)
      Dabei wird automatisch auf die Anzeige der nächsten Navigationsanweisung geschaltet.
      Während der Navigator auf dem Sperrbildschirm angezeigt wird, kann durch langes Tippen
      der Bildschirm wieder ausgeschaltet werden. Dazu muss jedoch in den Einstellungen die
      "Bedienungshilfe" im System aktiviert werden.
    - Um den Navigator zu **beenden** muss der **Clear-Button** (Kreuz-Symbol) verwendet werden.
    - Neben dem Navigationsfenster wird eine **permanente Benachrichtigung** erzeugt.
        - Diese wird im **Hintergrund** mit neuen Daten vom Fahrplan-Provider **erneuert**.
        - Das Aussehen entspricht der Anzeige der nächsten Aktion im Navigationsfenster
        - Wenn sich die erwartete Zeit oder das Abfahrtsgleis ändert, sowie 6 und 2 Minuten vor der
          erwarteten Zeit wird ein **Signalton** abgespielt.
    - Die **letzten Ereignisse** werden auf einer weiteren Seite neben der Ansicht des Fahrtverlaufs
      und der nächsten Anweisung angezeigt. Zwischen den Seiten kann man durch rechts bzw. links
      Wischen wechseln.
    - Die nächste Anweisung kann auch **per Sprache angesagt** werden, wobei man einstellen kann, ob
      dies nie, immer, oder nur bei angeschlossenen Kopfhörern (um die Mitreisenden nicht zu stören)
      passieren soll.
    - Die **Lautstärke** bei Ausgabe über den Medienkanal kann einstellbar angehoben werden.
    - Man kann optional einen **Reisewecker** aktivieren, wobei man die Anzahl der Minuten
      setzt, zu denen der Wecker vor der Abfahrt oder Ankunft an einer Station ausgelöst wird.
      Zusätzlich können Standardzeiten festgelegt werden, für den Beginn der Reise sogar pro einzelner Station.
      Durch diese Standardzeiten werden die Reisewecker bei zukünftigen Reisen automatisch aktiviert.
    - Es ist möglich, **Ereignis-Benachrichtigungen** ausgeben zu lassen. Diese Funktion wurde vor allem
      geschaffen, um Navigations-Anweisungen auf **Smart-Watches** anzeigen zu lassen.
    - **mehr Funktionen** in Zukunft **geplant**.
- In der Trip-Details-Ansicht gibt es eine weitere Funktion zum **Teilen der Reise inklusive einem Link**,
  mit dem der Empfänger diese Reise in Öffi-NG laden und öffnen kann.
- **Reisen** aus der eigenen App eines Fahrplananbieters können von dort **an Öffi übergeben** werden,
  indem die Reise von dort geteilt wird, und als Ziel-App Öffi angegeben wird.
  Das ist bisher für die Deutsche Bahn realisiert, wenn man die Reise vom "DB Navigator" aus teilt.
- Das **Handling der App-Icons** wurde neu gestaltet:
    - Nur noch das Icon für die Verbindungssuche wird im Launcher angezeigt.
      Das Vorhandensein von 3 Icons hatte Nutzer verwirrt, weil dieses Android-Konzept allgemein
      unbekannt ist.
    - Das Icon zum Start der Verbindungssuche ist nun das App-Icon. An diesem App-Icon gibt es
      Verknüfungen, die durch langes Halten sichtbar werden, und mit denen die beiden anderen
      Hauptfunktionen gestartet werden können.
    - Die bisherigen Icons können aus der App heraus erzeugt werden. Diese Funktion findet man
      in den Einstellungen.
    - Es werden statt der alten Icons nun Adaptive Icons verwendet. Außerdem gibt es Monochrome Icons,
      die vom Pixel-Launcher als Themed Icons verwendet werden können.
- Das **Übernehmen einer Position aus Karten-Apps** wie Locus (durch Teilen-Funktion) ist nun (wieder) möglich.
  Weiterhin kann auch aus Google Maps heraus eine Position von der Karte in Öffi durch die Teilen-Funktion genutzt werden.
- Anzeige der **Landkarten** ist nun auch **im Portrait-Modus** möglich.
  Dazu gibt es im Action-Bar einen zusätzlichen Button, um die Kartenanzeige ein- und auszuschalten.
  Außerdem enthält die Karte einen Button, um diese zu schließen. 
- Die **Pixel-Auflösung der Kartendarstellung** kann in den Einstellungen angepasst werden,
  um mehr oder weniger Details zu sehen, bei gleichzeitiger Veränderung der Schriftgröße in der Karte.
- **Fahrtrouten** können **in externen Karten-Apps** angezeigt werden.
  Dazu gibt es Menüpunkte im Teilen-Menü in der Trip-Detail-Ansicht,
  wobei der Export als GPX oder KML zur Auswahl stehen.
- Wenn in der Trip-Details-Ansicht das Location-Tracking eingeschaltet ist, werden aus der
  aktuellen Position und der aktuellen Zeit **berechnete Zeiten** in magenta angezeigt,
  zusätzlichstatt zu den vom Netzwerk-Provider gelieferten Zeiten. Die Anzeige erfolgt
  in zwei Zeilen, kann aber auf eine Zeile verdichtet werden, sofern sich die Zeiten nicht
  deutlich von den Zeiten vom Netzwerk unterscheiden, und diese Funktion in den Einstellungen
  aktiviert ist.
- Wenn in der Trip-Details-Ansicht das Location-Tracking eingeschaltet ist, werden
  zu jeder zukünftigen Ankunft **verbleibende Zeit und Entfernung** angezeigt.
- Durck **Klicken auf die Zeit** bei einem Halt in der **Trip-Details-Ansicht** werden
  detaillierte Zeitinformationen angezeigt.
- Durch Klick auf das "H"-Symbol der Abfahrt- oder Ankunft-Haltestelle wird deren
  **Koordinate als Adresse bei der Verbindungssuche** verwendet.
  Dadurch wird nicht die Abfahrt an der Haltestelle erzwungen, sondern ggf. auch ein Fußweg
  zu einer anderen Haltestelle berücksichtigt.
- Beim Wechsel des Verkehrsnetzes werden die bereits gesuchten Orte (als Adresse) übernommen,
  um mit dem anderen Provider die gleiche Verbindung suchen zu können.
- Neue Funktion: **Alternative Ortssuche**
    - für die Suche nach Orten kann nun auch ein alternativer Provider verwendet werden.
    - Hierzu gibt es in der Verbindungssuche bei der Eingabe der Ortsnamen einen Menüpunkt,
      der für die nächste Eingabe den Provider für die Ortssuche umstellt.
    - Es können damit allerdings nur Adressen gesucht werden, keine Haltestellen.
    - In Public Transport Enabler (PTE) gibt es eine neue Klassenhierarchie.
    - Bisher wurde als einziger Provider Nominatim implementiert.
- Die **Eingabe der Zeit** und der "Los"-Button bei der Verbindungssuche sind jetzt standardmäßig
  **oberhalb der Ortseingabe**. Das kann in den Einstellungen rückgängig gemacht werden.
- Verbesserung der **Datum und Zeiteingabe**:
  - die Datum- und Zeiteingabe-Dialoge erfordern nicht mehr, Ok zu klicken
  - wenn Eingabe von Zeit oder Datum erforderlich ist, fragt die App automatisch danach
  - langes Drücken des Buttons für die Wahl des Zeitmodus schaltet zwischen "jetzt"
    und "abfahren um ..." um und fragt automatisch nach der Zeit
- Bei der **Ortseingabe** werden **Buttons** angezeigt zum Auswählen des Standorts, aus Kontakten,
  aus den Favoriten, und zur Aktivierung der alternativen Suche.
- Die **Auflösung von Kontaktadressen** funktioniert nun mit allen Netzwerken.
- Die **Vorschläge bei der Ortssuche** berücksichtigen nun auch die **Favoriten**.
- **Netzwerke** können als **Favorit** markiert werden.
- Beim **Auswählen des Netzwerks** kann ein Text zum **Filtern** der Liste eingegeben werden.
- **Linienpläne** können als **Favorit** markiert werden.
- **Linienpläne** können als **PDF** geladen werden.
  Eine vorherige Umwandlung in PNG-Format ist somit nicht mehr notwendig.
- **Splash-Screen** explizit hinzugefügt. Dadurch wird er z.B. auch auf MIUI-Geräten unter Android 12 angezeigt.
- Neue Funktion: **Sprachbefehle**
    - Verfügbar, wenn in den Einstellungen aktiviert, und die Spracherkennung muss auf dem Gerät installiert sein
    - Wird das Hauptmenü geöffnet, dann horcht das Gerät auf eine Spracheingabe.
    - Wird ein bekanntes Befehlsformat erkannt, so wird der Befehl ausgeführt. Verfügbare Befehle sind wie folgt.
    - Verbindungsanfrage:
      - "(ZEIT) von Hamburg nach Berlin Spandau"
      - "(ZEIT) von Hamburg über Hannover nach Berlin Spandau" oder "(ZEIT) von Hamburg nach Berlin Spandau über Hannover"
    - Abfahrten:
      - "(ZEIT) Abfahrten in Köln Hauptbahnhof"
    - "(ZEIT)" ist eine optionale Zeitangabe:
      - Beispiele: "um 12 Uhr", "um 12 Uhr 13", "in einer Stunde", "in 2 Stunden", "in 1 Minute", "in 30 Minuten" 
- Unterstützung von **Zeitzonen**:
    - Öffi behandelt Zeitangaben nun sofern möglich mit Berücksichtigung zugehöriger Zeitzonen.
    - In den **Einstellungen** gibt es dazu die Auswahl
      - System: alle Zeitangaben werden in der Zeitzone angezeigt, die der Anwender im Gerät eingestellt hat.
        Dies entspricht dem alten Verhalten von Öffi.
      - Verkehrsnetz: Zeitangaben, die vom Netzwerk kommen oder damit zu tun haben, also insbesondere von Fahrtereignissen,
        werden in der Zeitzone des Netzwerk-Providers angezeigt.
      - Lokation: Zeitangaben, die vom Netzwerk mit einer Zeitzone geliefert wurden, werden auch mit dieser angezeigt.
        Das ist insbesondere bei Fahrten über Zeitzonengrenzen sinnvoll.
        Dies ist das neue Standardverhalten.
    - Für die Verwendung lokationsbezogener Zeitstempel, muss dies vom jeweiligen Netzwerk-Provider unterstützt werden.
      - Provider, die auf DB-Web basieren (z.B. Deutschlandticket), unterstützen dies nicht.
        Hier gibt es bei Fahrten mit Zeitzonenwechsel unerwünschte Effekte.
      - Für internationale Fahrten kann z.B. der Provider "Deutsche Bahn International" verwendet werden.
- Neue Funktion: **Gespeicherte Reisen**
    - Reisen können in der Trip-Details-Ansicht gespeichert werden.
    - Navigierte Reisen werden automaticatisch gespeichert.
    - Gespeicherte Reisen werden in der Verbindungssuche angezeigt.
    - Gespeicherte Reisen werden nach einer konfigurierbaren Zeit gelöscht.
    - Die alte Funktion der zuletzt angesehenen Reisen wird standardmäßig nicht mehr angezeigt.
      Sie kann in den Einstellungen aktiviert werden, und ist weiterhin im Kontextmenü vorhanden.
- Neue Funktion: **Fahrermodus**
    - Wenn eine Fahrt verfolgt wird, dann wird automatisch die Ortung aktiviert.
    - Wenn eine Fahrt angezeigt wird, wird der Button zum Starten der Navigation bis zur Endhaltestelle angezeigt.
    - In der Anzeige des Fahrtverlaufs öffnet ein Klick auf eine Station die Anzeige der dortigen Abfahrten.
      Das Kontextmenü kann weiterhin über langes Halten geöffnet werden.
    - Bei GPS-basierter Prognose werden die Zeiten farbig angezeigt: grün=pünktlich,
      rot=verspätet, blau=verfrüht
    - **Einsatzplanung**: wie Verbindungen für Fahrgäste, jedoch getrennter Anwendungsbereich
      und optimiert für Direktverbindungen und spezifische Transportmittel.
    - **Einsatzführung**: Navigation für Fahrer von Haltestelle zu Haltestelle.
    - **Ansage** der nächsten Halte, Linie und Richtung während Fahrt zur Information der Fahrgäste.
      (Das Mobilgerät des Fahrers sollte dafür an einen entsprechenden Lautsprecher angeschlossen werden)
    - **Einsatzalarme**: der Fahrer wird an demnächst beginnende Fahrten per Wecker erinnert.
    - ... weitere in Zukunft ...
- Neue Funktion: **Backup der Einstellungen**
    - Die Einstellungen der App können mittels der Backup-Funktion in eine Datei exportiert werden.
    - Die Einstellungen in der zuvor gespeicherten Datei können in die App zurückgeladen werden.
- Neue Funktion: **Personalisierung von Anwendungs-Resourcen**
    - Eine Properties-Datei kann in die App geladen werden, um die vordefinierten Resource-Werte zu überschreiben,
      wie Strings, Zahlen, Booleans oder Farben.
    - siehe [Dokumentation](https://github.com/santawho/oeffi-ng/wiki/Customization)
- Neue Funktion: **Fahrten in der Nähe** unter Berücksichtigung der Erreichbarkeit zu Fuß
    - In der Ansicht der nahegelegenen Haltestellen gibt es nun eine weitere Darstellungsweise.
      Diese wird durch das **Fußgängersymbol** aktiviert.
    - In dieser Ansicht werden die an den nahegelegenen Haltestellen gefundenen Abfahrten
      nach **Fahrten gruppiert** und innerhalb der Fahrtgruppe nach der Zeit sortiert,
      zu der man spätestens **vom aktuellen Suchpunkt zu Fuß losgehen** muss, um die Abfahrt
      zu erreichen.
    - Man kann diese Ansicht also auch als Zu-Fuß-Abgänge vom gewählten Suchpunkt verstehen,
      und somit den Suchpunkt als **virtuelle Fußgänger-Haltestelle**.
- Neue Funktion: **Fahrzeuginformation**
    - Diese Funktion ist auch bekannt als "Wagenreihung"
    - Aus der Trip-Details-Ansicht können die Informationen über Fahrzeuge
      und deren Halteorte am Bahnsteig der jeweiligen Einsteigshalte angezeigt werden.
    - Die Verfügbarkeit der Funktion ist abhängig vom Netzwerk-Provider.
      Bisher nur für Provider die auf DB-Web basieren.
- Neue Funktion: **Rate-Limiting**
    - in der Public-Transport-Enabler Library gibt es nun eine lokale Begrenzung der
      Menge der Anfragen an den Auskunfts-Server.
- Neue Funktion: **Netzwerk-Statistik**
    - es ist möglich die Anzahl der Anfragen an den Auskunfts-Server anzuzeigen
    - außerdem werden die aktiven Rate-Limits angezeigt inkl. eines Messbalkens
    - dazu muss die Funktion in den Einstellungen aktiviert werden.
- **Neue Netzwerke**:
    - Üstra
    - KVB
    - RMV
    - TPG
    - BLS
    - Rivier
    - SBM
    - Motis-basiert:
      - Transitous 
      - RNV (durch directions.nwex.de)
    - Irish Rail
    - search.ch (verbesserte Version der Basis von Transportr)
    - Open Journey Planner basiert:
      - Swiss Open Transport Data (erfordert persönliches Access-Token)
      - oev-info.ch (Swiss Open Transport Data mit Site-Token)
      - BLS
    - ...
- Integration des Anschluss-Scores von **Bahn-Vorhersage** (bahnvorhersage.de).
  In den Einstellungen-Verbindungen kann die Abfrage von **Zusatzinformationen** aktiviert werden.
  Dadurch werden bei Netzwerk-Providern, die auf den Daten der Deutschen Bahn (DB) basieren,
  beim Anzeigen der Trip-Details die Anschlussbewertungen von Bahn-Vorhersage geladen und
  durch einen bei fallender Wahrscheinlichkeit größer werdenden **roten Hintergrund** signalisiert.
- In "Über Öffi" wird bei Preview-Versionen, wie dieser, ein Link angeboten, über den die aktuelle
  **APK zum Update heruntergeladen** werden kann. Weiterhin werden dort andere Links angepasst, wenn
  erforderlich.
- **Korrekturen an bestehender Funktionalität**, wo Probleme aufgefallen sind.
- [[für Entwickler: ein zusätzliches Projekt-Setup (u.a. aktuelles Gradle), wodurch die Anwendung **mit Android Studio entwickelt** werden kann.]]

Diese Version kann parallel zu Öffi aus dem Playstore installiert werden. Man hat dann 2 mal 3
Start-Icons. Die von Öffi NG sind die mit dem helleren Gelbton.
