Nachdem wir in [Erstellen eines Endpunktes von Grund auf](https://github.com/Wiesenwischer/nservicebus-workshop-de/wiki/Erstellen-eines-Endpunktes-von-Grund-auf) das Verständnis aufgebaut und die Grundlage für einen produktionsreifen Endpunkt geschaffen haben, beginnen wir jetzt mit der Erstellung eines verteilten Systems mit mehreren Endpunkten und setzten dabei auf eine nachrichtenbasierte Kommunikation zwischen diesen.
Dabei greifen wir auf Vorlagen aus dem Paket [WiesenwischerTemplates](https://www.nuget.org/packages/WiesenwischerTemplates) zurück. Das Paket beinhaltet neben den bereits erwähnten Vorlagen aus der Einführung auch eine Vorlage für einen Endpunkt, der auf die dort beschriebene Schritte aufsetzt.
Mit den verschieden Vorlagen aus dem Paket können wir uns voll auf die Implementierung der fachlichen Anforderungen konzentrieren und bauen dabei auf eine produktionsreife Infrastruktur auf.

> Anmerkung: Die aus [Erstellen eines Endpunktes von Grund auf](https://github.com/Wiesenwischer/nservicebus-workshop-de/wiki/Erstellen-eines-Endpunktes-von-Grund-auf) erstellten Building Blocks sind ebenfalls mit den bekannten Namen als Pakete auf [nuget](https://www.nuget.org/profiles/Wiesenwischer) verfügbar und werden als solche in den Vorlagen wieder verwendet.

## Einleitung

Die Anwendung, die wir erstellen, implementiert einen fiktiven Internetshop inkl. der im Backend notwendigen Auftragsverarbeitung und Lagerverwaltung - wenn auch für den Workshop stark vereinfacht. 

Ein Benutzer kann dabei über eine Website ein Produkt bestellen. Nach der Bestellung wird geprüft, ob das Produkt noch in ausreichender Menge vorhanden ist. Gleichzeitig wird der Bestellung ein Zeitfenster zugeteilt in dessen Rahmen der Auftrag storniert werden kann. Erst wenn das Zeitfenster verstrichen ist und wenn das Produkt auch verfügbar ist wird der Auftrag freigegeben.

Unsere Lösung umfasst dabei zwei logische Services:
- `Sales`
    Sales wiederum beinhaltet zwei Endpunkte:
    - `Sales.ECommerce`   
    ist der eigentliche Webshop und stellt somit den Einstieg und die UI als Webanwendung bereit.
    - `Sales.Ordering`
    ist ein Backend-Dienst, der die eigentliche Auftragsbearbeitung verantwortet.
- `Stock`
    Stock beinhaltet nur einen Endpunkt, der für die Reservierung der Produkte verantwortlich ist.

## Erste Schritte
Wir beginnen zunächst wieder mit der Erstellung einen leeren Projektmappe im Ordner `src` und benennen diese `Showcase`.
Die logischen Servicegrenzen bilden wir in Unterordnern ab und starten unsere Implementierung mit `Sales`.


1. Senden eines Kommandos
1. Mehrere Endpunkte
1. Veröffentlichen von Ereignissen
1. Einführung in Sagas
    1. Timeouts



