## Einleitung
Nachdem wir in [Erstellen eines Endpunktes von Grund auf](https://github.com/Wiesenwischer/nservicebus-workshop-de/wiki/Erstellen-eines-Endpunktes-von-Grund-auf) das Verständnis aufgebaut und die Grundlage für einen produktionsreifen Endpunkt geschaffen haben, beginnen wir jetzt mit der Erstellung eines verteilten Systems mit mehreren Endpunkten und setzten dabei auf eine nachrichtenbasierte Kommunikation zwischen diesen.
Dabei greifen wir auf Vorlagen aus dem Paket [WiesenwischerTemplates](https://www.nuget.org/packages/WiesenwischerTemplates) zurück. Das Paket beinhaltet neben den bereits erwähnten Vorlagen aus der Einführung auch eine Vorlage für einen Endpunkt, der auf die dort beschriebene Schritte aufsetzt.
Mit den verschieden Vorlagen aus dem Paket können wir uns voll auf die Implementierung der fachlichen Anforderungen konzentrieren und bauen dabei auf eine produktionsreife Infrastruktur auf.

> Anmerkung: Die aus [Erstellen eines Endpunktes von Grund auf](https://github.com/Wiesenwischer/nservicebus-workshop-de/wiki/Erstellen-eines-Endpunktes-von-Grund-auf) erstellten Building Blocks sind ebenfalls mit den bekannten Namen als Pakete auf [nuget](https://www.nuget.org/profiles/Wiesenwischer) verfügbar und werden als solche in den Vorlagen wieder verwendet.

## Showcase

Die Anwendung, die wir erstellen, implementiert einen fiktiven Internetshop inkl. der im Backend notwendigen Auftragsverarbeitung und Lagerverwaltung - wenn auch für den Workshop stark vereinfacht. 

Ein Benutzer kann dabei über eine Website ein Produkt bestellen. Nach der Bestellung wird geprüft, ob das Produkt noch in ausreichender Menge vorhanden ist. Gleichzeitig wird der Bestellung ein Zeitfenster zugeteilt in dessen Rahmen der Auftrag storniert werden kann. Erst wenn das Zeitfenster verstrichen ist und wenn das Produkt auch verfügbar ist wird der Auftrag freigegeben.

Unsere Lösung umfasst dabei zwei logische Services:

### Sales
Sales beinhaltet zwei Endpunkte:
- `Sales.ECommerce`   
ist der eigentliche Webshop und stellt somit den Einstieg und die UI als Webanwendung bereit.
- `Sales.Ordering`
ist ein Backend-Dienst, der die eigentliche Auftragsbearbeitung verantwortet.

### Stock
    Stock beinhaltet nur einen Endpunkt, der für die Reservierung der Produkte verantwortlich ist.

## Erste Schritte

Wir beginnen zunächst wieder mit der Erstellung einen leeren Projektmappe im Ordner `src` und benennen diese `Showcase`.
Die logischen Servicegrenzen bilden wir in Unterordnern ab und starten unsere Implementierung mit `Sales`.

## Erstellen des Webshops

Den Webshop implementieren wir als `Blazor Server App` und setzen dabei `SignalR` ein.
Um unseren Webshop (und somit unsere Client UI) zu erstellen sind zunächst folgende Schritte notwendig:
- Erstellen des Blazor-Projekts
- Hinzufügen der SignalR-Bibliothek
- Hinzufügen des SignalR-Hubs
- Hinzufügen des Endpunktes für den SignalR-Hub
- Hinzufügen einer Razor-Komponente für das Erstellen eines Auftrages

Damit wir Nachrichten versenden uns empfangen können sind zudem folgende Schritte notwendig:
- Hinzufügen unserer Customization-Bibliotheken aus den Building Blocks
- Hinzufügen und konfigurieren des NServiceeBus-Endpunkts
- Hinzufügen der Docker-Unterstützung

Die o.a. Schritte können Schritt-für-Schritt durchgeführt werden. Ein Link dazu ist unter [Weiterführende Links](#weiterführende-links) zu finden.
Alternativ kann aber auch aus dem Repository der Stand mit dem Tag `showcase-starting-point` ausgecheckt werden. Dieser enthält die o.a. Schritte bereits.

## Senden eines Kommandos

### Was sind Nachrichten

Eine Nachricht ist eine Sammlung von Daten die für die Kommunikation zwischen zwei Endpunkten in eine Richtung (one-way) gesendet wird.
Nachrichten im NServiceBus-Framework werden als einfache (POCO) Klassen definiert.
Wir behandeln zunächst die Nachrichtenart: Kommandos (commands).
Später behandeln wir das [Publizieren von Ereignissen](#publizieren-von-ereignissen) (events).

Beispiel eines Kommandos:
````csharp
public class PlaceOrder
{
    public string ClientId { get; set; }
    public string ProductId { get; set; }
}
````

### Organisieren von Nachrichten

Nachrichten sind Datenkontrakte (data contracts) und werden somit zwischen verschiedenen Endpunkten geteilt. Sie sollten deshalb nicht in der Assembly des Endpunktes definiert werden, sondern in eine separate Klassenbibliothek ausgelagert werden.

Eine Bibliothek für Nachrichten sollte eigenständig sein, sie sollte also nur die Nachrichtenklassen sowie alle unterstützenden Klassen die für die Definition der Nachrichten notwendig sind beinhalten. Dies umfasst z.B. Enumerationen die in den Nachrichten der Bibliothek verwendet werden.

Wir verzichten deshalb auch auf die Verwendung von Marker-Interfaces - wie im ersten Teil kurz erklärt - und verwenden für die Konfiguration der Nachrichtenarten das Feature diese mittels Konventionen definieren zu können. 

### Erzeugen der Nachrichten-Assembly
Wie erzeugen zunächst eine Nachrichten-Assembly die die Nachrichten für `Sales`enthält.

1. Erzeugen der Projektmappe (Solution) unter `Sales` ein neues Projekt erzeugen undKlassenbibliothek (Class Library project) wählen.
1. Als Namen `Sales.Messages' vergeben.
1. Die automatisch erstellte Datei `Class1.cs` aus dem Projekt entfernen.
1. Im Projekt `Sales.ECommerce` eine Referenz auf `Sales.Messages` hinzufügen.

## Mehrere Endpunkte

## Publizieren von Ereignissen

## Einführung in Sagas

### Timeouts

## Weiterführende Links
- [Use ASP.NET Core SignalR with Blazor](https://docs.microsoft.com/en-us/aspnet/core/blazor/tutorials/signalr-blazor?view=aspnetcore-6.0&tabs=visual-studio&pivots=server)
- [Erstellen des Webshop-Projektes](Erstellen-des-WebshopsProjektes)

