## Einleitung
Nachdem wir in [Erstellen eines Endpunktes von Grund auf](https://github.com/Wiesenwischer/nservicebus-workshop-de/wiki/Erstellen-eines-Endpunktes-von-Grund-auf) das Verständnis aufgebaut und die Grundlage für einen produktionsreifen Endpunkt geschaffen haben, beginnen wir jetzt mit der Erstellung eines verteilten Systems mit mehreren Endpunkten und setzen dabei auf eine nachrichtenbasierte Kommunikation zwischen diesen.
Dabei greifen wir auf Vorlagen aus dem Paket [WiesenwischerTemplates](https://www.nuget.org/packages/WiesenwischerTemplates) zurück. Das Paket beinhaltet neben den bereits erwähnten Vorlagen aus der Einführung auch eine Vorlage für einen Endpunkt, der auf die dort beschriebene Schritte aufsetzt.
Mit den verschieden Vorlagen aus dem Paket können wir uns voll auf die Implementierung der fachlichen Anforderungen konzentrieren und bauen dabei auf eine produktionsreife Infrastruktur auf.

> Anmerkung: Die aus [Erstellen eines Endpunktes von Grund auf](https://github.com/Wiesenwischer/nservicebus-workshop-de/wiki/Erstellen-eines-Endpunktes-von-Grund-auf) erstellten Building Blocks sind ebenfalls mit den bekannten Namen als Pakete auf [nuget](https://www.nuget.org/profiles/Wiesenwischer) verfügbar und werden als solche in den Vorlagen wieder verwendet.

## Showcase

Die Anwendung, die wir erstellen, implementiert einen fiktiven Internetshop inkl. der im Backend notwendigen Auftragsverarbeitung und Lagerverwaltung - wenn auch für den Workshop stark vereinfacht. 

Ein Benutzer kann dabei über eine Website ein Produkt bestellen. Nach der Bestellung wird geprüft, ob das Produkt überhaupt vorhanden ist. Gleichzeitig wird der Bestellung ein Zeitfenster zugeteilt in dessen Rahmen der Auftrag storniert werden kann. Erst wenn das Zeitfenster verstrichen ist und wenn das Produkt auch verfügbar ist wird der Auftrag freigegeben.

Unsere Lösung umfasst dabei zwei logische Services:

### Sales
Sales beinhaltet zwei Endpunkte:
- `Sales.ECommerce`   
ist der eigentliche Webshop und stellt somit den Einstieg und die UI als Webanwendung bereit.
- `Sales.Ordering`
ist ein Backend-Dienst, der die eigentliche Auftragsbearbeitung verantwortet.

### Stock
    Stock beinhaltet nur einen Endpunkt `Stock.Inventory`, der für die Reservierung der Produkte verantwortlich ist.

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
- Hinzufügen der Customization-Bibliotheken (verfügbar auf [nuget](https://www.nuget.org/profiles/Wiesenwischer)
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
    public string OrderId { get; set; }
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

1. Erzeugen der Projektmappe (Solution) unter `Sales` ein neues Projekt erzeugen und Klassenbibliothek (Class Library project) wählen.
1. Als Namen `Sales.Messages' vergeben.
1. Die automatisch erstellte Datei `Class1.cs` aus dem Projekt entfernen.
1. Im Projekt `Sales.ECommerce` eine Referenz auf `Sales.Messages` hinzufügen.

### Erstellen einer Nachricht

Wir erstellen unser erstes Kommando im Order `Commands`.
````csharp
namespace Sales.Messages.Commands
{
    public class PlaceOrder
    {
        public string? OrderId { get;set; }
        public string? ClientId { get; set; }
        public string? ProductId { get; set; }
    }
}
````

### Senden der Nachricht

Im Projekt `Sales.ECommerce` wird bereits ein NServiceBUs-Endpunkt entprechend konfiguriert. Der Aufruf der Methode `UseNServiceBus` führt dazu, das neben dem Hochfahren des Endpunktes die Instanz auch im Container als Typ `IMessageSession` registriert wird.
Über dieses Interface können wir u.a. Nachrichten versenden.
Dazu definieren wir einfach eine Abhängigkeit in `ProductsHub` indem wir hier entsprechend den Konstruktor definieren:
````csharp
public ProductsHub(IMessageSession messageSession, ILogger<ProductsHub> logger)
{
    _messageSession = messageSession ?? throw new ArgumentNullException(nameof(messageSession));
    _logger = logger;
}
````
> Anmerkung: Um Log-Einträge im Hub einzubauen erwarten wir auch eine entsprechende Logger-Instanz.

Über die in der Klasse zwischengespeicherte Instanz können wir jetzt unser Kommando versenden. Wir implementieren dazu die Methode `PlaceOrder' wie folgt:
````csharp
public async Task PlaceOrder(Product product)
{
    var placeOrder = new PlaceOrder
    {
        OrderId = Guid.NewGuid().ToString(),
        ClientId = this.Context.ConnectionId,
        ProductId = product.Identifier
    };

    try
    {
        await _messageSession.Send(placeOrder);
    }
    catch (Exception e)
    {
        _logger.LogError(e, "Error sending command '{CommandName}'", nameof(PlaceOrder));
        throw;
    }
}
````

Wenn wir jetzt den Code ausführen, werden wir feststellen, dass das Senden der Nachricht eine Exception auslöst.
Das hat zu diesem Zeitpunkt zwei Gründe:
1. Wir haben für das Kommando `PlaceOrder` noch kein Ziel konfiguriert
2. Es existieren die Nachrichtentabellen des Zielendpunktes noch nicht

Der ersten Punkt lässt sich schnell abarbeiten.
Dem zweiten Punkt widmen wir uns in [Empfangen und Verarbeiten von Nachrichten](#empfangen-und-verarbeiten-von-nachrichten)

### Konfigurieren des Routings

Wir haben die Konfiguration des Routings für den Zielendpunkt in der Erstellung unserer Vorlage entsprechend vorbereitet.
Um das Ziel sowie das dazugehörige Schema zu definieren passen wir entsprechend in der `Program.cs` die Anweisung `UseSqlServer` an:
````csharp
.UseSqlServer(configuration.GetConnectionString(TransportConnectionStringName),
    schemaName: ContextName,
    transport =>
    {
        // Here we configure our message routing
        var routing = transport.Routing();
        routing.RouteToEndpoint(typeof(PlaceOrder), "Ordering");

        transport.UseSchemaForEndpoint("Ordering", "Sales");
    });
````

## Empfangen und Verarbeiten von Nachrichten

### Erstellen eines weiteren Endpunktes

Wir erstellen für die Verarbeitung einen neuen Endpunkt im Ordner 'Sales'.
Dazu verwenden wir unsere Vorlage.

> Anmerkung: Sollte das Vorlagenpaket `WiesenwischerTemplates` noch nicht installiert sein, kann dies mit folgendem Kommando auf der Konsole durchgeführt werden:
    ```` 
    dotnet new -i WiesenwischerTemplates
    ````

1. In der Konsole in das Verzeichnis 'src/ShowCase/Sales' wechseln.
1. Erzeugen eines neuen Endpunkt-Projektes mit dem Namen 'Sales.Ordering'.
````
dotnet new nsbendpoint-docker -p Sales.Ordering
````
1. Hinzufügen des Projektes zur Projektmappe
1. Hinzufügen einer Referenz auf `Sales.Messages`, um Zugriff auf unsere Nachricht `PlaceOrder` zu bekommen.
1. Anpassen des Schemas auf 'Sales'
1. Anpassen des Endpunktnamens auf 'Ordering'
1. Hinzufügen zur Container-Orchestriering (docker-compose)

### Erstellen eines Handlers 

Nachdem wir den neuen Endpunkt erstellt haben, können wir jetzt dem Projekt einen Handler für unser Kommando hinzufügen.

1. Erstellen eines Orders `Application`
1. Erstellen eines Unterordners `Handlers`
1. Erstellen einer neuen Klasse mit dem Namen `PlaceOrderHandler`
1. Definieren der Klasse als `public` und implementieren der Schnittstelle `IHandleMessages<PlaceOrder>`
1. Hinzufügen einer Logger-Instanz.
1. Innerhalb der `Handle`-Methode die Logger-Instanz nutzen, um den Empfang der Nachricht entsprechend zu protokollieren.

Die Klasse `PlaceOrderHandler` sollte jetzt wie folgt aussehen:
````csharp
public class PlaceOrderHandler :
    IHandleMessages<PlaceOrder>
{
    private readonly  ILogger _logger;

    public PlaceOrderHandler(ILogger<PlaceOrderHandler> logger)
    {
            _logger = logger ?? throw new ArgumentNullException(nameof(logger));
    }

    public Task Handle(PlaceOrder message, IMessageHandlerContext context)
    {
        _logger.LogInformation("Received PlaceOrder: {@Message}", message);
        return Task.CompletedTask;
    }
}
````

## Publizieren von Ereignissen

### Ereignisse 

Ein Ereignis (event) ist eine weitere Nachrichtenart die an einen oder mehrere Empfänger publiziert wird. Im Gegensatz zu einem Kommando (command), das nur an einen Empfänger gesendet wird.
Die Erstellung eines Ereignisses sowie die Behandlung erfolgt genauso wie bei einem Kommando.

### Erstellen eines Ereignisses

Wir erstellen unser erstes Ereignis im Order `Events`.
````csharp
namespace Sales.Messages.Events
{
    public class OrderPlaced
    {
        public string? OrderId { get; set; }
        public string? ClientId { get; set; }
        public string? ProductId { get; set; }
    }
}
````

### Publizieren des Ereignisses

Wir publizieren das Ereignis indem wir die `Handle`-Methode der Klasse  `PlaceOrderHandler`entsprechend anpassen:
````csharp
public Task Handle(PlaceOrder message, IMessageHandlerContext context)
{
    _logger.LogInformation("Received PlaceOrder: {@Message}", message);

    var orderPlaced = new OrderPlaced
    {
        OrderId = message.OrderId,
        ClientId = message.ClientId,
        ProductId = message.ProductId
    };
    return context.Publish(orderPlaced);
}
````

## Abonieren von Ereignissen

### Erstellen eines weiteren Endpunktes

Wir wollen das Ereignis `OrderPlaced` im Endpunkt `Stock.Inventory` abonieren, um zu prüfen, ob das georderte Produkt überhaupt verfügbar ist.
Dazu erstellen wir uns wieder über die Vorlage zunächst einen neuen Endpunkt.

1. Das Unterverzeichnis für Stock erzeugen
1. In der Konsole in das Verzeichnis 'src/ShowCase/Stock' wechseln.
1. Erzeugen eines neuen Endpunkt-Projektes mit dem Namen 'Stock.Inventory'.
````
dotnet new nsbendpoint-docker -p Stock.Inventory
````
1. Hinzufügen des Projektes zur Projektmappe in den Order `Stock`
1. Hinzufügen einer Referenz auf `Sales.Messages`, um Zugriff auf unsere Nachricht `OrderPlaced` zu bekommen.
1. Anpassen des Schemas auf 'Stock'
1. Anpassen des Endpunktnamens auf 'Inventory'
1. Hinzufügen zur Container-Orchestriering (docker-compose)

### Erstellen eines Subscribers (Abonnenten)

1. Erstellen eines Orders `Application`
1. Erstellen eines Unterordners `Handlers`
1. Erstellen einer neuen Klasse mit dem Namen `OrderPlacedHandler`
1. Definieren der Klasse als `public` und implementieren der Schnittstelle `IHandleMessages<OrderPlaced>`
1. Hinzufügen einer Logger-Instanz.
1. Innerhalb der `Handle`-Methode die Logger-Instanz nutzen, um den Empfang der Nachricht entsprechend zu protokollieren.

````csharp
public class OrderPlacedHandler
    : IHandleMessages<OrderPlaced>
{
    private readonly ILogger _logger;

    public OrderPlacedHandler(ILogger<OrderPlacedHandler> logger)
    {
        _logger = logger ?? throw new ArgumentNullException(nameof(logger));
    }

    public Task Handle(OrderPlaced message, IMessageHandlerContext context)
    {
        _logger.LogInformation("Received OrderPlaced: {@Message}", message);
        return Task.CompletedTask;
    }
}
````

### Prüfen des Auftrages

Als nächstes Erweitern wir den Handler dahingehend, dass dieser überprüft, ob die empfangene ProductId gültig ist.
Wenn dies der Fall ist, publizieren wir das Ereignis `OrderStockConfirmed`, ansonsten `OrderStockRejected`.

1. Erstellen einer Nachrichten-Assembly für Stock
1. Hinzufügen des Events `OrderStockConfirmed`
````csharp
namespace Stock.Messages.Events
{
    public class OrderStockConfirmed
    {
        public string? OrderId { get; set; }
    }
}
````
1. Hinzufügen des Events `OrderStockRejected`
````csharp
namespace Stock.Messages.Events
{
    public class OrderStockRejected
    {
        public string? OrderId { get; set; }
    }
}
````
1. Prüfung auf gültige ProductId und Veröffentlichen des entsprechenden Events
````csharp
using Sales.Messages.Events;
using Stock.Messages.Events;
using System.Collections.Generic;
using System.Threading.Tasks;
using ILogger = Microsoft.Extensions.Logging.ILogger;

namespace Stock.Inventory.Application.Handlers;

public class OrderPlacedHandler
    : IHandleMessages<OrderPlaced>
{
    private readonly ILogger _logger;

    public OrderPlacedHandler(ILogger<OrderPlacedHandler> logger)
    {
        _logger = logger ?? throw new ArgumentNullException(nameof(logger));
    }

    public async Task Handle(OrderPlaced message, IMessageHandlerContext context)
    {
        _logger.LogInformation("Received OrderPlaced: {@Message}", message);

        if (_availableProductsList.Contains(message.ProductId))
        {
            await context.Publish(new OrderStockConfirmed
            {
                OrderId = message.OrderId
            });
            _logger.LogInformation("Published {MessageType} for OrderId: {OrderId}",nameof(OrderStockConfirmed), message.OrderId);
        }
        else
        {
            await context.Publish(new OrderStockRejected
            {
                OrderId = message.OrderId
            });
            _logger.LogInformation("Published {MessageType} for OrderId: {OrderId}", nameof(OrderStockRejected), message.OrderId);
        }
    }

    private readonly List<string> _availableProductsList = new()
        {
            "videos", "documentation", "platform"
        };
}
````

## Einführung in Sagas

> Anforderung: Nach der Bestellung wird geprüft, ob das Produkt überhaupt vorhanden ist. Gleichzeitig wird der Bestellung ein Zeitfenster zugeteilt in dessen Rahmen der Auftrag storniert werden kann. Erst wenn das Zeitfenster verstrichen ist und wenn das Produkt auch verfügbar ist wird der Auftrag freigegeben.

Um die Anforderung zu erfüllen beschäftigen wir uns jetzt mit dem Thema `Saga`.

### Basics

Sagas ermöglichen uns den Zustand zwischen der Verarbeitung verschiedener Nachrichten zu speichern und bei der Verarbeitung der Nachrichten auf den aktuellen Zustand zuzugreifen. 

Um mit dem Thema zu beginnen werfen wir einen Blick auf den folgenden Code:
````csharp
    public class GracePeriod
        : IHandleMessages<OrderStockConfirmed>
        , IHandleMessages<OrderStockRejected>
    {
        private readonly ILogger _logger;

        public GracePeriod(ILogger<GracePeriod> logger)
        {
            _logger = logger ?? throw new ArgumentNullException(nameof(logger));
        }

        public Task Handle(OrderStockConfirmed message, IMessageHandlerContext context)
        {
            _logger.LogInformation("Received {MessageType} for OrderId: {OrderId}", nameof(OrderStockConfirmed), message.OrderId);
            return Task.CompletedTask;
        }

        public Task Handle(OrderStockRejected message, IMessageHandlerContext context)
        {
            _logger.LogInformation("Received {MessageType} for OrderId: {OrderId}", nameof(OrderStockRejected), message.OrderId);
            return Task.CompletedTask;
        }
    }
````

Bisher noch nicht wirklich etwas Besonderes, wir abonnieren und behandeln hier nur zwei Ereignisse innerhalb einer Klasse.
Wie erwähnt können Sagas jedoch auch ihren Zustand speichern. Das implementieren wir im nächsten Schritt.

### Saga-Zustand

Damit eine Saga den Zustand speichern kann muss die Klasse für den Zustand die Schnittstelle IContainSagaData implementieren.
> Anmerkung: Alternativ kann unsere Zustandsklasse auch von der Klasse `ContainSagaData` erben, dann müssen die Eigenschaften aus dem Interface nicht extra implementiert werden.

Beginnen wir also mit der Implementierung unserer Zustandsklasse:
````
public class GracePeriodState : IContainSagaData
{
    public Guid Id { get; set; }
    public string Originator { get; set; }
    public string OriginalMessageId { get; set; }
    public bool StockConfirmed { get; set; }
}
````
oder alternativ:
````csharp
public class GracePeriodState : ContainSagaData
{
    public bool StockConfirmed { get; set; }
}
````
> Wohin mit der Klasse?
Der Zustand einer Saga ist privat für die Saga. Keine anderen Komponenten sollten Zugriff auf deren Zustand haben. Daher bietet sich an, die Zustandsklasse als geschachteltete Klasse in der Saga zu erstellen. Dies verdeutlich auch noch einmal die enge Bindung der Saga und ihrem Zustand.

Um der Sage bekanntzugeben, welche Klasse die Zustandklasse ist, vererben wir von `Saga<TData>` wobei `TData` die Typ Zustandsklasse ist:
````csharp
public class GracePeriod : Saga<GracePeriod.GracePeriodState>
    , IHandleMessages<OrderStockConfirmed>
    , IHandleMessages<OrderStockRejected>
{
    private readonly ILogger _logger;

    public GracePeriod(ILogger<GracePeriod> logger)
    {
        _logger = logger ?? throw new ArgumentNullException(nameof(logger));
    }

    public Task Handle(OrderStockConfirmed message, IMessageHandlerContext context)
    {
        _logger.LogInformation("Received {MessageType} for OrderId: {OrderId}", nameof(OrderStockConfirmed), message.OrderId);
        return Task.CompletedTask;
    }

    public Task Handle(OrderStockRejected message, IMessageHandlerContext context)
    {
        _logger.LogInformation("Received {MessageType} for OrderId: {OrderId}", nameof(OrderStockRejected), message.OrderId);
        return Task.CompletedTask;
    }

    public class GracePeriodState : ContainSagaData
    {
        public bool StockConfirmed { get; set; }
    }
}
````

Innerhalb der Saga haben wir über die Eigenschaft `Data` Zugriff auf den Zustand.

Die Vererbung von Saga<TData> zwingt uns jedoch noch die abstrakte Methode `ConfigureHowToFindSaga` zu implementieren.
````csharp
protected override void ConfigureHowToFindSaga(SagaPropertyMapper<GracePeriodState> mapper)
{
   throw new NotImplementedException();
}
````
Dabei belassen wir es erstmal und schauen uns zunächst an, wie denn Sagas gestartet werden.

### Wie werden Sagas initiiert bzw. gestartet?

Erst einmal wird überhaupt geprüft, welche Saga denn beim Empfang einer Nachricht überhaupt in Frage kommt.
Dann wird entschieden, ob eine neue Saga-Instanz überhaupt initiiert werden darf.
Dazu muss der Saga mitgeteilt werden, welche Nachrichten überhaupt eine neue Saga starten dürfen.
Dafür tauschen wir das Interface `IHandleMessages` gegen `IAmStartedByMessages`.
> Achtung: Dies müssen wir für alle Nachrichten machen, die die Saga theoretisch starten können. Dabei ist zu bedenken das Nachrichten out-of-order verarbeitet werden können.

Wir tauschen also erst einmal das Interface für beide Nachrichten aus:
````csharp
public class GracePeriod : Saga<GracePeriod.GracePeriodState>
    , IAmStartedByMessages<OrderStockConfirmed>
    , IAmStartedByMessages<OrderStockRejected>
````

Aber woher weiss die Saga, dass eine neue Instanz erstellt werden muss, oder eine vorhandene Instanz inkl. Zustand bereits existiert.
Genau dies steuern wir in der Methode `ConfigureHowToFindSaga`.

Als erstes einmal erweitern wir unsere Zustandklasse dahingehend, dass diese die Eigenschaft `OrderId` erhält.
````csharp
        public class GracePeriodState : ContainSagaData
        {
            public string OrderId { get; set; }
            public bool StockConfirmed { get; set; }
        }
````

Dann definieren wir ein Mapping zwischen den eingehenden Nachricht und der Saga.
Dies erfolgt über folgenden Ausdruck:
````csharp
mapper.MapSaga(sagaData => sagaData.SagaPropertyName)
    .ToMessage<MyMessageType>(message => message.MessagePropertyName);
````

Für unseren Fall verwenden wir jeweils die OrderId für die Beziehung:
````csharp
mapper.MapSaga(state => state.OrderId)
    .ToMessage<OrderStockConfirmed>(msg => msg.OrderId)
    .ToMessage<OrderStockRejected>(msg => msg.OrderId);
````

### Auftrags-Verarbeitung und Saga-Fertigstellung

Wir erweitern unsere Nachrichten-Assembly zunächst um ein weiteres Event `OrderAccepted`:
````csharp
namespace Sales.Messages.Events
{
    public class OrderAccepted
    {
        public string? OrderId { get; set; }
    }
}
````

Um die Verarbeitung unseren Anforderungen entsprechend voranzutreiben erweitern wir die Saga noch wie folgt:
````csharp
using Sales.Messages.Events;
using Stock.Messages.Events;
using ILogger = Microsoft.Extensions.Logging.ILogger;

namespace Sales.Ordering.Application.Sagas
{
    public class GracePeriod : Saga<GracePeriod.GracePeriodState>
        , IAmStartedByMessages<OrderStockConfirmed>
        , IAmStartedByMessages<OrderStockRejected>
    {
        private readonly ILogger _logger;

        protected override void ConfigureHowToFindSaga(SagaPropertyMapper<GracePeriodState> mapper)
        {
            mapper.MapSaga(state => state.OrderId)
                .ToMessage<OrderStockConfirmed>(msg => msg.OrderId)
                .ToMessage<OrderStockRejected>(msg => msg.OrderId)
        }

        public GracePeriod(ILogger<GracePeriod> logger)
        {
            _logger = logger ?? throw new ArgumentNullException(nameof(logger));
        }

        public async Task Handle(OrderStockConfirmed message, IMessageHandlerContext context)
        {
            _logger.LogInformation("Received {MessageType} for OrderId: {OrderId}", nameof(OrderStockConfirmed), message.OrderId);

            Data.StockConfirmed = true;
            await ContinueOrderProcess(context);
        }

        public Task Handle(OrderStockRejected message, IMessageHandlerContext context)
        {
            _logger.LogInformation("Received {MessageType} for OrderId: {OrderId}", nameof(OrderStockRejected), message.OrderId);
            
            MarkAsComplete();
            return Task.CompletedTask;
        }

        private async Task ContinueOrderProcess(IMessageHandlerContext context)
        {
            if (Data.GracePeriodIsOver && Data.StockConfirmed)
            {
                await context.Publish(new OrderAccepted
                {
                    OrderId = Data.OrderId
                });
            }
        }

        public class GracePeriodState : ContainSagaData
        {
            public string OrderId { get; set; }
            public bool GracePeriodIsOver { get; set; }
            public bool StockConfirmed { get; set; }
        }
    }
}
````

> Anmerkung: Das Zuweisen der Eigenschaft `OrderId` ist nicht notwendig. da dies unsere so genannte Correlation Id ist, kann dies NServiceBus für uns automatisch übernehmen.

Aber wie soll jemals die Eigenschaft `GracePeriodIsOver` auf True gesetzt werden? Wie kann man dies überhaupt erreichen?
Dazu schauen wir uns ein weites Feature von Sagas an: [Timeouts](#timeouts)

### Timeouts

- `GracePeriodExpired.cs`
````csharp
namespace Sales.Ordering.Application.Sagas;

public class GracePeriodExpired
{
}
````

- `GracePeriod.cs`
````csharp
using System.ComponentModel.DataAnnotations.Schema;
using Sales.Messages.Events;
using Stock.Messages.Events;
using ILogger = Microsoft.Extensions.Logging.ILogger;

namespace Sales.Ordering.Application.Sagas
{
    public class GracePeriod : Saga<GracePeriod.GracePeriodState>
        , IAmStartedByMessages<OrderPlaced>
        , IAmStartedByMessages<OrderStockConfirmed>
        , IAmStartedByMessages<OrderStockRejected>
        , IHandleTimeouts<GracePeriodExpired>
    {
        private readonly ILogger _logger;

        protected override void ConfigureHowToFindSaga(SagaPropertyMapper<GracePeriodState> mapper)
        {
            mapper.MapSaga(state => state.OrderId)
                .ToMessage<OrderPlaced>(msg => msg.OrderId)
                .ToMessage<OrderStockConfirmed>(msg => msg.OrderId)
                .ToMessage<OrderStockRejected>(msg => msg.OrderId);
        }

        public GracePeriod(ILogger<GracePeriod> logger)
        {
            _logger = logger ?? throw new ArgumentNullException(nameof(logger));
        }

        public async Task Handle(OrderPlaced message, IMessageHandlerContext context)
        {
            _logger.LogInformation("Received {MessageType} for OrderId: {OrderId}", nameof(OrderPlaced), message.OrderId);

            await RequestTimeout<GracePeriodExpired>(context, TimeSpan.FromMinutes(1));
        }

        public async Task Handle(OrderStockConfirmed message, IMessageHandlerContext context)
        {
            _logger.LogInformation("Received {MessageType} for OrderId: {OrderId}", nameof(OrderStockConfirmed), message.OrderId);

            Data.StockConfirmed = true;
            await ContinueOrderProcess(context);
        }

        public Task Handle(OrderStockRejected message, IMessageHandlerContext context)
        {
            _logger.LogInformation("Received {MessageType} for OrderId: {OrderId}", nameof(OrderStockRejected), message.OrderId);
            
            MarkAsComplete();
            return Task.CompletedTask;
        }

        public async Task Timeout(GracePeriodExpired state, IMessageHandlerContext context)
        {
            Data.GracePeriodIsOver = true;
            await ContinueOrderProcess(context);
        }

        private async Task ContinueOrderProcess(IMessageHandlerContext context)
        {
            if (Data.GracePeriodIsOver && Data.StockConfirmed)
            {
                await context.Publish(new OrderAccepted
                {
                    OrderId = Data.OrderId
                });
            }
        }

        public class GracePeriodState : ContainSagaData
        {
            public string OrderId { get; set; }
            public bool GracePeriodIsOver { get; set; }
            public bool StockConfirmed { get; set; }
        }
    }
}
`````

## Weiterführende Links
- [Use ASP.NET Core SignalR with Blazor](https://docs.microsoft.com/en-us/aspnet/core/blazor/tutorials/signalr-blazor?view=aspnetcore-6.0&tabs=visual-studio&pivots=server)
- [Erstellen des Webshop-Projektes](Erstellen-des-WebshopsProjektes)
- [Saga Basics](https://docs.particular.net/tutorials/nservicebus-sagas/1-saga-basics/)
- [Saga Timeouts](https://docs.particular.net/tutorials/nservicebus-sagas/2-timeouts/)