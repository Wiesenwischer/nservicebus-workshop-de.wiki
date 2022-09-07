# Vorbereitung

Wir beginnen damit eine leere Projektmappe in Visual Studio zu erstellen.
Anschließend erstellen wir einen neuen Endpunkt mithilfe einer von Particluar bereitgestellten Vorlage, welchen wir dann entsprechend unseren Anforderungen an ein produktionsreifen Endpunkt anpassen und erweitern.

Die Installation des Templates erfolgt über das folgende Kommando:
````
dotnet new --install ParticularTemplates
````

## Erstellen einer Projektmappe und Anlegen des Projektes

### 1. Erstellen einer Projektmappe `Microservices-Templates`
- Erstellen eines Unterverzeichnisses `src`. 
- Starten von Visual Studio und eine neue leere Projektmappe mit dem Namen `Microservices-Templates` anlegen.

### 2. Erstellen des Projektes für den Endpunkt und hinzufügen zur Projektmappe
````
dotnet new nsbdockercontainer --name NServiceBusEndpoint
dotnet sln add "NServiceBusEndpoint/NServiceBusEndpoint.csproj"
````

### 3. Anpassen des Zielframeworks in der Projektdatei
Als TargetFramework legen wir `net60` fest.

## Hinzufügen der Docker-Unterstützung

### Docker-Unterstützung zum Projekt hinzufügen
- Zum Hinzufügen der Docker-Unterstützung im Projektmappen-Explorer auf dem Projekt `NServiceBusEndpoint` das Kontextmenü aufrufen und 
'Hinzufügen\\Docker-Unterstützung...' wählen
- Als Zielbetriebssystem 'Linux' wählen
- Die Abfrage ob die bereits vorhandene Datei 'Dockerfile' überschrieben werden soll mit 'Ja' beantworten. Somit wird durch Visual Studio eine neue Datei erstellt, die bereits alle Anpassungen für das .NET-Framework 6.0 beinhaltet. Danach kann über 'F5' das Projekt gebaut und als Docker-Container gestartet werden.
- Ergänzen der Transportkonfiguration um 'StorageDirectory'
````csharp
transportExtensions.StorageDirectory(".learningtransport");
````
> Hinweis: Ohne die Ergänzung wird beim Starten der Anwendung wird eine Ausnahme ausgelöst, da das 'StorageDirectory' für den Transport 'LearningTransport' innerhalb des Containers nicht existiert. Dies könnten wir zunächst ignorieren, da wir in einem der nächsten Schritten, den Transport gegen einen produktionsreifen austauschen. Um dennoch die Anwendung wieder lauffähig zu gestalten, ergänzen wir die Transportkonfiguration entsprechend.
Danach ist das Projekt wieder lauffähig.
### Containerorchestrator hinzufügen
Da unsere Lösung in den nachfolgenden Schritten um weitere Container-Lösungen ergänzt wird, bereiten wir jetzt noch 'docker-compose' als Containerorchestrator vor.
- Im Projektmappen-Explorer auf dem Projekt 'NServiceBusEndpoint' das Kontextmenü aufrufen und 'Hinzufügen\\Unterstützung für Containerorchestrator...' wählen
- Als Containerorchestrator 'docker-compose' auswählen
- Als Zielbetriebssystem 'Linux' wählen
Danach ist das neu erstelle Projekt 'docker-compose' unser Startprojekt. Mittels F5 können somit alle relevanten Projekte mit angehängtem Debugger aus Visual Studio heraus gestartet werden.
> Sollte das Projekt 'docker-compose' nicht als Startprojekt festgelegt sein, sollte dies jetzt über das Kontextmenü entsprechend neu festgelegt werden. Dazu das Kontextmenü auf dem Projekt 'docker-compose' aufrufen und 'Als Startprojekt festlegen' wählen.

Die `docker-compose.override.yml` ergänzen wir zudem noch wie folgt:
````yml
version: '3.4'

services:
  nservicebusendpoint:
    environment:
      - DOTNET_ENVIRONMENT=Development

````
Dies setzt den Namen des Hosting-Environment entsprechend auf 'Development'.

## Abarbeiten der TODOs

### 1. TODO: consider moving common endpoint configuration into a shared project

Dieses ToDo erinnert uns daran, darüber nachzudenken, die Konfigurationsanweisungen, die für alle unsere Endpunkte gleich sind in ein gemeinsames Projekt auszulagern. Da wir in diesem Workshop die notwendigen Schritte zur Konfiguration eines produktionsreifen Endpunkt erst einmal nach und nach erörtern und implementieren werden wir dieses TODO erst einmal so stehen lassen. Wir kommen darauf zu einem späteren Zeitpunkt zurück.

### 2. TODO: give the endpoint an appropriate name

Da unser Projekt ein Template werden soll, ist der Endpunktname zunächst noch nicht so relevant. Generell den Projektnamen als Endpunktnamen zu verwenden ist durchaus keine schlechte Idee. Um den Code jedoch etwas aufgeräumter zu gestalten, machen wir hier ein Refactoring und lagern die Zeichenfolge in eine Konstante aus. Danach ist dieses ToDo für uns erledigt. 
Das Refactoring besteht aus den folgenden Schritten:
- Hinzufügen der Konstante zu der Klasse `Program`
````csharp
private const string EndpointName = "NServiceBusEndpoint";
````
- Verwendung der Konstante
````csharp
var endpointConfiguration = new EndpointConfiguration(EndpointName);
````
Danach sollte der Code in `Program.cs` wie folgt aussehen:
````csharp
using System;
using System.Diagnostics;
using System.Threading.Tasks;
using Microsoft.Extensions.Hosting;
using NServiceBus;
using Microsoft.Extensions.Logging;

namespace NServiceBusEndpoint
{
    static class Program
    {
        private const string EndpointName = "NServiceBusEndpoint";

        public static void Main(string[] args)
        {
            CreateHostBuilder(args).Build().Run();
        }

        static IHostBuilder CreateHostBuilder(string[] args)
        {
            return Host.CreateDefaultBuilder(args)
                .UseConsoleLifetime()
                .ConfigureLogging(logging =>
                {
                    logging.AddConsole();
                })
                .UseNServiceBus(ctx =>
                {
                    // TODO: consider moving common endpoint configuration into a shared project
                    // for use by all endpoints in the system

                    var endpointConfiguration = new EndpointConfiguration(EndpointName);

                    // TODO: ensure the most appropriate serializer is chosen
                    // https://docs.particular.net/nservicebus/serialization/
                    endpointConfiguration.UseSerialization<NewtonsoftSerializer>();

                    endpointConfiguration.DefineCriticalErrorAction(OnCriticalError);

                    // TODO: remove this condition after choosing a transport, persistence and deployment method suitable for production
                    if (Environment.UserInteractive && Debugger.IsAttached)
                    {
                        // TODO: choose a durable transport for production
                        // https://docs.particular.net/transports/
                        var transportExtensions = endpointConfiguration.UseTransport<LearningTransport>();
                        transportExtensions.StorageDirectory(".learningtransport");

                        // TODO: choose a durable persistence for production
                        // https://docs.particular.net/persistence/
                        endpointConfiguration.UsePersistence<LearningPersistence>();

                        // TODO: create a script for deployment to production
                        endpointConfiguration.EnableInstallers();
                    }

                    // TODO: replace the license.xml file with your license file

                    return endpointConfiguration;
                });
        }

        static async Task OnCriticalError(ICriticalErrorContext context)
        {
            // TODO: decide if stopping the endpoint and exiting the process is the best response to a critical error
            // https://docs.particular.net/nservicebus/hosting/critical-errors
            try
            {
                await context.Stop();
            }
            finally
            {
                FailFast($"Critical error, shutting down: {context.Error}", context.Exception);
            }
        }

        static void FailFast(string message, Exception exception)
        {
            try
            {
                // TODO: decide what kind of last resort logging is necessary
                // TODO: when using an external logging framework it is important to flush any pending entries prior to calling FailFast
                // https://docs.particular.net/nservicebus/hosting/critical-errors#when-to-override-the-default-critical-error-action
            }
            finally
            {
                Environment.FailFast(message, exception);
            }
        }
    }
}
````

### 3. TODO: ensure the most appropriate serializer is chosen

Dieses ToDo ist schnell erfüllt. Über das Template wird bereits der Newtonsoft-Serializer konfiguriert. Ohne diese Zeile würde standardmässig der XML-Serializer verwendet. Json ist aber in den meisten Fällen die bessere Wahl, so dass wir es hier bei Json (mittels Newtonsoft) belassen und nur das ToDo entfernen.

### 4. TODO: choose a durable transport for production

Dies ist einer der komplexeren Schritte. Da wir in unserer vorhandenen Infrastruktur bereits auf den SQL-Server setzen, bietet sich als Transport der `SqlServerTransport` an. Wir werden unsere Endpunktkonfiguration deshalb entsprechend Schritt-für-Schritt für den Sql-Server vorbereiten.

#### Eine Instanz des SQL-Servers zur Infrastruktur hinzufügen
Wir ergänzen unsere Infrastruktur um einen Docker-Container, der eine Instanz des Sql-Servers für unsere Entwicklung bereitstellt.
In einer späteren Produktionsumgebung sollte dieser durch eine entsprechende Hochverfügbarkeitslösung in der jeweiligen Infrastruktur bereitgestellt werden. Hierzu verwenden wir eine Verbindungszeichenfolge, die zur Laufzeit entsprechend konfiguriert werden kann.

Um den Sql-Server zu unserer Docker-Infrastruktur hinzuzufügen fügen wir im Abschnitt `services` folgenden Eintrag vor dem Eintrag `nservicebusendpoint` in der `docker-compose.yml` ein:
````yml
  sqldb:
    image: "mcr.microsoft.com/mssql/server"
````
Auch ergänzen wir den Eintrag 'nservicebusendpoint' um folgende Zeilen:
````yml
    depends_on:
      - sqldb
````
Zudem ergänzen wir die `docker-compose.override.yml` ebenfalls um den Eintrag für den Sql-Server:
````yml
  sqldb:
    ports:
      - "1533:1433"
    environment:
      SA_PASSWORD: "P@ssw0rd!#"
      ACCEPT_EULA: "Y"
````

Die komplette `docker-compose.yml` sollte nun wie folgt aussehen:
````yml
version: '3.4'

services:
  sqldb:
    image: "mcr.microsoft.com/mssql/server"

  nservicebusendpoint:
    image: ${DOCKER_REGISTRY-}nservicebusendpoint
    build:
      context: .
      dockerfile: NServiceBusEndpoint/Dockerfile
    depends_on:
      - sqldb
````
Und die 'cocker-compose.override.yml' wie folgt:
````yml
version: '3.4'

services:
  sqldb:
    ports:
      - "1533:1433"
    environment:
      SA_PASSWORD: "P@ssw0rd!#"
      ACCEPT_EULA: "Y"

  nservicebusendpoint:
    environment:
      - DOTNET_ENVIRONMENT=Development
````
#### Hinzufügen des entsprechenden NuGet-Pakets

Dazu geben wir der Package-Manager-Konsole folgenden Befehl ein:
````
install-package NServiceBus.Transport.SqlServer NServiceBusEndpoint
````
oder ergänzen alternativ die Projektdatei um den Eintrag:
````csharp
<PackageReference Include="NServiceBus.Transport.SqlServer" Version="6.3.4" />
````
> Hinweis: Die neuere Implementierung des Sql-Server-Trabsports basiert auf dem 'Microsoft.Data.SqlClient'. Es existiert auch eine Implementierung basierend auf System.Data.SqlClient.  Wir entscheiden uns hier aber für die neuere Implementierung und somit für das Paket 'NServiceBus.Transpoprt.SqlServer'.

#### Verwendung und Konfiguration des Sql-Server-Transports

Dazu tauschen wir die Zeilen für die Verwendung des Learning-Transports durch folgende Zeilen aus:
````csharp
var connection = @"Data Source=sqldb;Database=Messaging;User ID=sa;Password=P@ssw0rd!#;Max Pool Size=100";

var transport = endpointConfiguration.UseTransport<SqlServerTransport>();
transport.ConnectionString(connection);
transport.DefaultSchema("dbo");
transport.UseSchemaForQueue("error", "dbo");
transport.UseSchemaForQueue("audit", "dbo");

var subscriptions = transport.SubscriptionSettings();
subscriptions.DisableSubscriptionCache();
subscriptions.SubscriptionTableName(
    tableName: "Subscriptions",
    schemaName: "dbo");
````
Jetzt entfernen wir noch den entsprechenden TODO-Eintrag.

### 5. TODO: choose a durable persistence for production

Aus dem gleichen Grund wie für den Transport entscheiden wir uns als Persistenz ebenfalls den Sql-Server zu verwenden.
In späteren Schritten werden wir u.a. Geschäftsdaten mittels EntityFramework lesen und schreiben.

Um den SQL-Server als Persistenz zu verwenden müssen wir zunächst das entsprechende NuGet-Paket 'NServiceBus.Persistence.Sql' referenzieren.

Bevor wir jedoch das Paket für die Persistenz hinzufügen, stellen wir sicher, das für das Paket 'Newtonsoft.Json' die passende Version verwendet wird.
Dazu referenzieren wir 'Newtonsoft.Json' direkt im Projekt.

> Anmerkung: Dies ist notwendig, da die unterschiedlichen Pakete je nach Version eine unterschiedliche Version von 'Newtonsoft.Json' verwenden (können). In diesem Zusammenhang macht es auch Sinn, die verwendeten Pakete (insbesondere die in dieser Anleitung verwendeten Versionen) auf neuere Versionen zu überprüfen um eventuelle Versionskonflikte zu lösen.

Dazu führen wir die folgenden Befehle in der Package-Manager-Konsole aus:
````
install-package Newtonsoft.Json NServiceBusEndpoint -version 13.0.1
install-package NServiceBus.Persistence.Sql NServiceBusEndpoint -version 6.5.1
````
oder ergänzen alternativ die Projektdatei um die Einträge:
````csharp
<PackageReference Include="newtonsoft.json" Version="13.0.1" />
<PackageReference Include="NServiceBus.Persistence.Sql" Version="6.5.1" />
````
Zudem ergänzen wir die using-Anweisungen in 'Program.cs' um den Eintrag:
````csharp
using Microsoft.Data.SqlClient;
````

Um den Sql-Server als Persistenz zu konfigurieren ergänzen wir die Konfigurationsschritte um folgende Zeilen:
````csharp
var persistence = endpointConfiguration.UsePersistence<SqlPersistence>();
persistence.ConnectionBuilder(
  connectionBuilder: () =>
  {
    return new SqlConnection(connection);
  });
  var dialect = persistence.SqlDialect<SqlDialect.MsSqlServer>();
  persistence.TablePrefix("");
````
Und entfernen ebenfalls den entsprechenden ToDo-Eintrag.

Unsere 'Program.cs' sollte zu diesem Zeitpunkt folgenden Inhalt aufweisen:
````csharp
using Microsoft.Data.SqlClient;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;
using NServiceBus;
using System;
using System.Diagnostics;
using System.Threading.Tasks;

namespace NServiceBusEndpoint
{
    static class Program
    {
        private const string EndpointName = "NServiceBusEndpoint";

        public static void Main(string[] args)
        {
            CreateHostBuilder(args).Build().Run();
        }

        static IHostBuilder CreateHostBuilder(string[] args)
        {
            return Host.CreateDefaultBuilder(args)
                .UseConsoleLifetime()
                .ConfigureLogging(logging =>
                {
                    logging.AddConsole();
                })
                .UseNServiceBus(ctx =>
                {
                    // TODO: consider moving common endpoint configuration into a shared project
                    // for use by all endpoints in the system

                    var endpointConfiguration = new EndpointConfiguration(EndpointName);

                    endpointConfiguration.UseSerialization<NewtonsoftSerializer>();

                    endpointConfiguration.DefineCriticalErrorAction(OnCriticalError);

                    // TODO: remove this condition after choosing a transport, persistence and deployment method suitable for production
                    if (Environment.UserInteractive && Debugger.IsAttached)
                    {
                        var connection = @"Data Source=sqldb;Database=Messaging;User ID=sa;Password=P@ssw0rd!#;Max Pool Size=100";

                        var transport = endpointConfiguration.UseTransport<SqlServerTransport>();
                        transport.ConnectionString(connection);
                        transport.DefaultSchema("dbo");
                        transport.UseSchemaForQueue("error", "dbo");
                        transport.UseSchemaForQueue("audit", "dbo");

                        var subscriptions = transport.SubscriptionSettings();
                        subscriptions.DisableSubscriptionCache();

                        subscriptions.SubscriptionTableName(
                            tableName: "Subscriptions",
                            schemaName: "dbo");

                        var persistence = endpointConfiguration.UsePersistence<SqlPersistence>();
                        persistence.ConnectionBuilder(
                            connectionBuilder: () =>
                            {
                                return new SqlConnection(connection);
                            });
                        var dialect = persistence.SqlDialect<SqlDialect.MsSqlServer>();
                        persistence.TablePrefix("");

                        endpointConfiguration.EnableOutbox();

                        // TODO: create a script for deployment to production
                        endpointConfiguration.EnableInstallers();
                    }

                    // TODO: replace the license.xml file with your license file

                    return endpointConfiguration;
                });
        }

        static async Task OnCriticalError(ICriticalErrorContext context)
        {
            // TODO: decide if stopping the endpoint and exiting the process is the best response to a critical error
            // https://docs.particular.net/nservicebus/hosting/critical-errors
            try
            {
                await context.Stop();
            }
            finally
            {
                FailFast($"Critical error, shutting down: {context.Error}", context.Exception);
            }
        }

        static void FailFast(string message, Exception exception)
        {
            try
            {
                // TODO: decide what kind of last resort logging is necessary
                // TODO: when using an external logging framework it is important to flush any pending entries prior to calling FailFast
                // https://docs.particular.net/nservicebus/hosting/critical-errors#when-to-override-the-default-critical-error-action
            }
            finally
            {
                Environment.FailFast(message, exception);
            }
        }
    }
}
````

### 6. TODO: create a script for deployment to production

Für die Bereitstellung in eine Produktionsumgebung kommen mehrere Alternativen in Frage.
Da wir unsere Vorlage für einen Einsatz in einem Microservices-Umfeld erstellen und Continious Deployment einsetzen wollen, verfolgen wir hier den Ansatz, dass jeder Service eigenständig bereitgestellt werden kann und sich um die notwendigen Installationsschritte in Bezug auf Datenbank und Migration selbstständig kümmert. Hierfür setzen für Entity Framework Core ein und nutzen das Migration-Feature.

#### Implementation der Infrastruktur, die folgende Schritte beinhaltet:

- Vorbereitung

Zunächst müssen wir die entsprechenden Pakete für das EntityFramework installieren. Dazu führen wir die folgenden Befehle in der Package-Manager-Konsole aus:
````
install-package Microsoft.EntityFrameworkCore NServiceBusEndpoint -version 6.0.8
install-package Microsoft.EntityFrameworkCore.SqlServer NServiceBusEndpoint -version 6.0.8
install-package Microsoft.EntityFrameworkCore.Tools NServiceBusEndpoint -version 6.0.8
````
oder ergänzen alternativ die Projektdatei um die Einträge:
````csharp
    <PackageReference Include="Microsoft.EntityFrameworkCore" Version="6.0.8" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer" Version="6.0.8" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.Tools" Version="6.0.8">
      <PrivateAssets>all</PrivateAssets>
      <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
    </PackageReference>
````
Dann erstellen wir noch einen Unterordner 'Infrastructure', der den Code für die Infrastrukturkomponenten aufnimmt.

- Implementierung des DbContexts
  - Neue Klasse 'ApplicationDbContext' unter 'Infrastructure' hinzufügen
````csharp
using Microsoft.EntityFrameworkCore;

namespace NServiceBusEndpoint.Infrastructure
{
    public class ApplicationDbContext : DbContext
    {
        public const string DefaultSchema = "NServiceBusEndpoint";

        public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options) : base(options)
        {
        }

        protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
            modelBuilder.HasDefaultSchema(DefaultSchema);
        }
    }
}
````
- Hinzufügen der DesignTime-Unterstützung
  - Neue Klasse 'ApplicationDbContextDesignFactory' unter 'Infrastructure' hinzufügen
````csharp
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Design;

namespace NServiceBusEndpoint.Infrastructure
{
    public class ApplicationDbContextDesignFactory : IDesignTimeDbContextFactory<ApplicationDbContext>
    {
        public ApplicationDbContext CreateDbContext(string[] args)
        {
            var optionsBuilder = new DbContextOptionsBuilder<ApplicationDbContext>()
                .UseSqlServer("Server=.;Initial Catalog=Messaging;Integrated Security=True");

            return new ApplicationDbContext(optionsBuilder.Options);
        }       
    }
}
````

#### Erstellen der Migration

- Generieren der Migration
````
add-migration 'Initial' -startupproject NServiceBusEndpoint
````
Danach verschieben wir den durch die Generierung neu erstellten Order 'Migration' unter 'Infrastructure' damit der Code entsprechend strukturiert wird.

- Schema-Erstellung hinzufügen

Dazu erweitern wir die Up-Methode in der Migration wie folgt:
````csharp
migrationBuilder.EnsureSchema(name: ApplicationDbContext.DefaultSchema);
````

#### Einbinden der Migration

Damit die Migration beim Start der Anwendung einfach eingebunden werden kann schreiben wir uns eine Extension-Methode.
Für die Implementierung der Methode verwenden wir Polly, um die Anwendung robust gegen transiente Fehler bei der Migration zu machen.
Neben Polly benötigen wir dazu noch eine Referenz auf das Paket 'Microsoft.Data.SqlClient'.
Deswegen binden wir zunächst diese Pakete ein.
Über die Package-Manager-Konsole:
````
install-package Polly NServiceBusEndpoint -version 7.2.3
install-package Microsoft.Data.SqlClient -version 5.0.0
````
oder ergänzen alternativ die Projektdatei um die Einträge:
````csharp
    <PackageReference Include="Polly" Version="7.2.3" />
    <PackageReference Include="Microsoft.Data.SqlClient" Version="5.0.0" />
````
Danach erstellen wir uns zunächst einen Unterordner 'Extensions' und fügen eine Datei 'HostExtensions.cs' mit nachfolgendem Code hinzu:
````csharp
using Microsoft.Data.SqlClient;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;
using Polly;
using System;

namespace Microsoft.AspNetCore.Hosting
{
    public static class HostExtensions
    {
        public static IHost MigrateDbContext<TContext>(this IHost webHost, Action<TContext, IServiceProvider> seeder) where TContext : DbContext
        {
            using (var scope = webHost.Services.CreateScope())
            {
                var services = scope.ServiceProvider;

                var logger = services.GetRequiredService<ILogger<TContext>>();

                var context = services.GetService<TContext>();

                try
                {
                    logger.LogInformation("Migrating database associated with context {DbContextName}", typeof(TContext).Name);

                    var retry = Policy.Handle<SqlException>()
                         .WaitAndRetry(new TimeSpan[]
                         {
                             TimeSpan.FromSeconds(3),
                             TimeSpan.FromSeconds(5),
                             TimeSpan.FromSeconds(8),
                         });

                    retry.Execute(() => InvokeSeeder(seeder, context, services));

                    logger.LogInformation("Migrated database associated with context {DbContextName}", typeof(TContext).Name);
                }
                catch (Exception ex)
                {
                    logger.LogError(ex, "An error occurred while migrating the database used on context {DbContextName}", typeof(TContext).Name);
                }
            }

            return webHost;
        }

        private static void InvokeSeeder<TContext>(Action<TContext, IServiceProvider> seeder, TContext context, IServiceProvider services)
            where TContext : DbContext
        {
            context.Database.Migrate();
            seeder(context, services);
        }
    }
}
````
Die Methode erlaubt uns über einen Callback - auch wenn wir es derzeit noch nicht benötigen - auch das Ausführen von weiteren Code nach der Migration, um z.B. unsere Datenbank mit Seed-Daten anzureichern.

- Ergänzen der 'Program.cs'
  - Erweitern der usings
````csharp
using Microsoft.AspNetCore.Hosting;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;
using NServiceBusEndpoint.Infrastructure;
````
  - Schema für Persistence setzen
````csharp
dialect.Schema(ApplicationDbContext.DefaultSchema);
````
- Umbau der Methode 'Main' und Aufruf der Migration:
````csharp
public static void Main(string[] args)
{
  var host = CreateHostBuilder(args).Build();
  host.MigrateDbContext<ApplicationDbContext>((_, __) => {});
               
  host.Run();
}
- Entfernen des TODOs
````
Danach sollte die 'Program.cs' wie folgt aussehen:
````csharp
using Microsoft.AspNetCore.Hosting;
using Microsoft.Data.SqlClient;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;
using NServiceBus;
using NServiceBusEndpoint.Infrastructure;
using System;
using System.Diagnostics;
using System.Threading.Tasks;

namespace NServiceBusEndpoint
{
    static class Program
    {
        private const string EndpointName = "NServiceBusEndpoint";

        public static void Main(string[] args)
        {
            var host = CreateHostBuilder(args).Build();
            host.MigrateDbContext<ApplicationDbContext>((_, __) => {});
                
            host.Run();
        }

        static IHostBuilder CreateHostBuilder(string[] args)
        {
            var connection = @"Data Source=sqldb;Database=Messaging;User ID=sa;Password=P@ssw0rd!#;Max Pool Size=100;Trust Server Certificate=True";

            return Host.CreateDefaultBuilder(args)
                .UseConsoleLifetime()
                .ConfigureLogging(logging =>
                {
                    logging.AddConsole();
                })
                .UseNServiceBus(ctx =>
                {
                    // TODO: consider moving common endpoint configuration into a shared project
                    // for use by all endpoints in the system

                    var endpointConfiguration = new EndpointConfiguration(EndpointName);

                    endpointConfiguration.UseSerialization<NewtonsoftSerializer>();

                    endpointConfiguration.DefineCriticalErrorAction(OnCriticalError);

                    // TODO: remove this condition after choosing a transport, persistence and deployment method suitable for production
                    if (Environment.UserInteractive && Debugger.IsAttached)
                    {
                        var transport = endpointConfiguration.UseTransport<SqlServerTransport>();
                        transport.ConnectionString(connection);
                        transport.DefaultSchema("dbo");
                        transport.UseSchemaForQueue("error", "dbo");
                        transport.UseSchemaForQueue("audit", "dbo");

                        var subscriptions = transport.SubscriptionSettings();
                        subscriptions.DisableSubscriptionCache();

                        subscriptions.SubscriptionTableName(
                            tableName: "Subscriptions",
                            schemaName: "dbo");

                        var persistence = endpointConfiguration.UsePersistence<SqlPersistence>();
                        persistence.ConnectionBuilder(
                            connectionBuilder: () =>
                            {
                                return new SqlConnection(connection);
                            });
                        var dialect = persistence.SqlDialect<SqlDialect.MsSqlServer>();
                        dialect.Schema(ApplicationDbContext.DefaultSchema);
                        persistence.TablePrefix("");

                        endpointConfiguration.EnableOutbox();

                        endpointConfiguration.EnableInstallers();
                    }

                    // TODO: replace the license.xml file with your license file

                    return endpointConfiguration;
                })
                .ConfigureServices(services =>
                {
                    services.AddDbContext<ApplicationDbContext>(options =>
                           {
                               options.UseSqlServer(connection,
                                   sqlServerOptionsAction: sqlOptions =>
                                   {
                                       sqlOptions.MigrationsAssembly(typeof(Program).Assembly.GetName().Name);
                                       sqlOptions.EnableRetryOnFailure(maxRetryCount: 10, maxRetryDelay: TimeSpan.FromSeconds(30), errorNumbersToAdd: null);
                                   });
                           });
                });
        }

        static async Task OnCriticalError(ICriticalErrorContext context)
        {
            // TODO: decide if stopping the endpoint and exiting the process is the best response to a critical error
            // https://docs.particular.net/nservicebus/hosting/critical-errors
            try
            {
                await context.Stop();
            }
            finally
            {
                FailFast($"Critical error, shutting down: {context.Error}", context.Exception);
            }
        }

        static void FailFast(string message, Exception exception)
        {
            try
            {
                // TODO: decide what kind of last resort logging is necessary
                // TODO: when using an external logging framework it is important to flush any pending entries prior to calling FailFast
                // https://docs.particular.net/nservicebus/hosting/critical-errors#when-to-override-the-default-critical-error-action
            }
            finally
            {
                Environment.FailFast(message, exception);
            }
        }
    }
}
````

### 7. TODO: remove this condition after choosing a transport, persistence and deployment method suitable for production
Da wir in den Schritten zuvor einen produktionsreifen Transport, sowie eine Persistenzschicht und Bereitstellung gewählt und konfiguriert haben, können wir jetzt die Condition und das entsprechende TODO entfernen. 'System.Diagnostics' kann jetzt auch aus den using-Answeisungen herausgenommen werden.

Folgender Code-Abschnitt zeigt die 'Program.cs' nach dem Entfernen der Condition:
````csharp
using Microsoft.AspNetCore.Hosting;
using Microsoft.Data.SqlClient;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;
using NServiceBus;
using NServiceBusEndpoint.Infrastructure;
using System;
using System.Threading.Tasks;

namespace NServiceBusEndpoint
{
    static class Program
    {
        private const string EndpointName = "NServiceBusEndpoint";

        public static void Main(string[] args)
        {
            var host = CreateHostBuilder(args).Build();
            host.MigrateDbContext<ApplicationDbContext>((_, __) => { });

            host.Run();
        }

        static IHostBuilder CreateHostBuilder(string[] args)
        {
            var connection = @"Data Source=sqldb;Database=Messaging;User ID=sa;Password=P@ssw0rd!#;Max Pool Size=100;Trust Server Certificate=True";

            return Host.CreateDefaultBuilder(args)
                .UseConsoleLifetime()
                .ConfigureLogging(logging =>
                {
                    logging.AddConsole();
                })
                .UseNServiceBus(ctx =>
                {
                    // TODO: consider moving common endpoint configuration into a shared project
                    // for use by all endpoints in the system

                    var endpointConfiguration = new EndpointConfiguration(EndpointName);

                    endpointConfiguration.UseSerialization<NewtonsoftSerializer>();

                    endpointConfiguration.DefineCriticalErrorAction(OnCriticalError);

                    var transport = endpointConfiguration.UseTransport<SqlServerTransport>();
                    transport.ConnectionString(connection);
                    transport.DefaultSchema("dbo");
                    transport.UseSchemaForQueue("error", "dbo");
                    transport.UseSchemaForQueue("audit", "dbo");

                    var subscriptions = transport.SubscriptionSettings();
                    subscriptions.DisableSubscriptionCache();

                    subscriptions.SubscriptionTableName(
                        tableName: "Subscriptions",
                        schemaName: "dbo");

                    var persistence = endpointConfiguration.UsePersistence<SqlPersistence>();
                    persistence.ConnectionBuilder(
                        connectionBuilder: () =>
                        {
                            return new SqlConnection(connection);
                        });
                    var dialect = persistence.SqlDialect<SqlDialect.MsSqlServer>();
                    dialect.Schema(ApplicationDbContext.DefaultSchema);
                    persistence.TablePrefix("");

                    endpointConfiguration.EnableOutbox();

                    endpointConfiguration.EnableInstallers();

                    // TODO: replace the license.xml file with your license file

                    return endpointConfiguration;
                })
                .ConfigureServices(services =>
                {
                    services.AddDbContext<ApplicationDbContext>(options =>
                           {
                               options.UseSqlServer(connection,
                                   sqlServerOptionsAction: sqlOptions =>
                                   {
                                       sqlOptions.MigrationsAssembly(typeof(Program).Assembly.GetName().Name);
                                       sqlOptions.EnableRetryOnFailure(maxRetryCount: 10, maxRetryDelay: TimeSpan.FromSeconds(30), errorNumbersToAdd: null);
                                   });
                           });
                });
        }

        static async Task OnCriticalError(ICriticalErrorContext context)
        {
            // TODO: decide if stopping the endpoint and exiting the process is the best response to a critical error
            // https://docs.particular.net/nservicebus/hosting/critical-errors
            try
            {
                await context.Stop();
            }
            finally
            {
                FailFast($"Critical error, shutting down: {context.Error}", context.Exception);
            }
        }

        static void FailFast(string message, Exception exception)
        {
            try
            {
                // TODO: decide what kind of last resort logging is necessary
                // TODO: when using an external logging framework it is important to flush any pending entries prior to calling FailFast
                // https://docs.particular.net/nservicebus/hosting/critical-errors#when-to-override-the-default-critical-error-action
            }
            finally
            {
                Environment.FailFast(message, exception);
            }
        }
    }
}
````

### 8. TODO: replace the license.xml file with your license file

Hierzu kopieren wir einfach die neueste uns vorliegende Lizenzdatei und entfernen das TODO.

### 9. TODO: decide if stopping the endpoint and exiting the process is the best response to a critical error

Da unser Endpunkt in einem Docker-Container gehostet wird ist es durchaus eine gängige und gute Option, den Endpunkt bei kritischen Fehlern zu beenden.
Durch den Orchestrator kann z.B. die Option 'Restart=Always' gesetzt werden, was den Endpunkt danach wieder starten würde.
Wir lassen also den Code so wie durch die Vorlage erstellt und entfernen nur das TODO.

### 10. TODO: decide what kind of last resort logging is necessary & TODO: when using an external logging framework it is important to flush any pending entries prior to calling FailFast

Um dieses TODO abzuarbeiten müssen wir zunächst das gewählte Logging-Framework integrieren.
Wir wollen - wie in dem ersten Workshop zum Thema Microservices vorgestellt - ein Strukturiertes Logging einsetzen und Verwenden dazu 'Serilog'.

Da das Thema bereits im ersten Workshop ausgiebig behandelt wurde, hier nur eine kurze Zusammenfassung der notwendigen Schritte um das Logging zu integrieren:
- Referenzieren der Pakete
  - Serilog
  - Serilog.Extensions.Logging
  - Serilog.Sinks.Console
  - Serilog.Sinks.Http
  - Serilog.Settings.Configuration
  - Serilog.Extensions.Hosting
  - NServiceBus.Extensions.Logging
  - (optional) Microsoft.Extensions.Configuration
  - (optional) Microsoft.Extensions.Logging
> Hinweis: Die Pakete benötigten Referenzen auf die Pakete 'Microsoft.Extensions.Configuration' und 'Microsoft.Extensions.Logging' sind bereits implizit durch das Paket 'Microsoft.Extensions.Hosting' referenziert. Durch explizite Verweise wird jedoch die Verwendung der Pakete verdeutlicht.

- Using-Anweisungen in 'Program.cs' erweitern um:
````csharp
using Microsoft.Extensions.Configuration;
using Serilog;
using System.IO;
````
- Verwendung von Serilog konfigurieren 
````csharp
static Serilog.ILogger CreateSerilogLogger(this IConfiguration configuration, string applicationContext)
{
    string logstashUrl = configuration["Serilog:LogstashUrl"];

    return new Serilog.LoggerConfiguration()
        .MinimumLevel.Verbose()
        .Enrich.WithProperty("ApplicationContext", applicationContext)
        .Enrich.FromLogContext()
        .WriteTo.Console()
        .WriteTo.Http(string.IsNullOrWhiteSpace(logstashUrl) ? "http://logstash:8080" : logstashUrl, null)
        .ReadFrom.Configuration(configuration)
        .CreateLogger();
}
````
- Logging-Framework von NServiceBus mittels ExtensionsLoggerFactory für die Verwendung von Serilog konfigurieren
````csharp
static void ConfigureNServiceBusLogging()
{
    var extensionsLoggerFactory = new Serilog.Extensions.Logging.SerilogLoggerFactory();
    var nservicebusLoggerFactory = new NServiceBus.Extensions.Logging.ExtensionsLoggerFactory(extensionsLoggerFactory);
    NServiceBus.Logging.LogManager.UseFactory(nservicebusLoggerFactory);
}
````
- Konfigurations-Framework 'Microsoft.Extensions.Configuration' konfigurieren
````csharp
static IConfiguration GetConfiguration()
{
    var builder = new ConfigurationBuilder()
        .SetBasePath(Directory.GetCurrentDirectory())
        .AddJsonFile("appsettings.json", optional: false, reloadOnChange: true)
        .AddEnvironmentVariables();

    return builder.Build();
}
````    
- Methode 'CreateHostBuilder' anpassen
````csharp
        static IHostBuilder CreateHostBuilder(string[] args, IConfiguration configuration)
        {
            var connection = @"Data Source=sqldb;Database=Messaging;User ID=sa;Password=P@ssw0rd!#;Max Pool Size=100;Trust Server Certificate=True";

            return Host.CreateDefaultBuilder(args)
                .UseConsoleLifetime()
                .ConfigureAppConfiguration(x => x.AddConfiguration(configuration))
                .ConfigureLogging(logging =>
                {
                    logging.AddConsole();
                })
                .UseNServiceBus(ctx =>
                {
                    // TODO: consider moving common endpoint configuration into a shared project
                    // for use by all endpoints in the system

                    var endpointConfiguration = new EndpointConfiguration(EndpointName);

                    endpointConfiguration.UseSerialization<NewtonsoftSerializer>();

                    endpointConfiguration.DefineCriticalErrorAction(OnCriticalError);

                    var transport = endpointConfiguration.UseTransport<SqlServerTransport>();
                    transport.ConnectionString(connection);
                    transport.DefaultSchema("dbo");
                    transport.UseSchemaForQueue("error", "dbo");
                    transport.UseSchemaForQueue("audit", "dbo");

                    var subscriptions = transport.SubscriptionSettings();
                    subscriptions.DisableSubscriptionCache();

                    subscriptions.SubscriptionTableName(
                        tableName: "Subscriptions",
                        schemaName: "dbo");

                    var persistence = endpointConfiguration.UsePersistence<SqlPersistence>();
                    persistence.ConnectionBuilder(
                        connectionBuilder: () =>
                        {
                            return new SqlConnection(connection);
                        });
                    var dialect = persistence.SqlDialect<SqlDialect.MsSqlServer>();
                    dialect.Schema(ApplicationDbContext.DefaultSchema);
                    persistence.TablePrefix("");

                    endpointConfiguration.EnableOutbox();

                    endpointConfiguration.EnableInstallers();

                    return endpointConfiguration;
                })
                .UseSerilog()
                .ConfigureServices(services =>
                {
                    services.AddDbContext<ApplicationDbContext>(options =>
                           {
                               options.UseSqlServer(connection,
                                   sqlServerOptionsAction: sqlOptions =>
                                   {
                                       sqlOptions.MigrationsAssembly(typeof(Program).Assembly.GetName().Name);
                                       sqlOptions.EnableRetryOnFailure(maxRetryCount: 10, maxRetryDelay: TimeSpan.FromSeconds(30), errorNumbersToAdd: null);
                                   });
                           });
                });
        }
````
- Methode 'Main' anpassen
````csharp
public static int Main(string[] args)
{
    var configuration = GetConfiguration();
    Log.Logger = configuration.CreateSerilogLogger(EndpointName);
    ConfigureNServiceBusLogging();

    try
    {
        Log.Information("Configuring web host ({ApplicationContext})...", EndpointName);
        var host = CreateHostBuilder(args, configuration)
            .Build();

        host.MigrateDbContext<ApplicationDbContext>((_, __) => { });

        Log.Information("Starting web host ({ApplicationContext})...", EndpointName);
        host.Run();

        return 0;
    }
    catch (Exception ex)
    {
        Log.Fatal(ex, "Program terminated unexpectedly ({ApplicationContext})!", EndpointName);
        return 1;
    }
    finally
    {
        Log.CloseAndFlush();
    }
}
````
- Methode 'FailFast' anpassen
````csharp
static void FailFast(string message, Exception exception)
{
    try
    {
        Log.Fatal(message, exception);
        Log.CloseAndFlush();
    }
    finally
    {
        Environment.FailFast(message, exception);
    }
}
````
- Hinzufügen der Konfigurationsdatei 'appsettings.json'

- Hinzufügen des ELK-Stacks zur docker-compose

Detaillierte Informationen hierzu sind ist zu finden unter: https://github.com/Wiesenwischer/elk-workshop-de

Der Vollständigkeit halber ein Auszug der Dateien nach dem Bearbeiten:
- 'Program.cs'
````csharp
using Microsoft.AspNetCore.Hosting;
using Microsoft.Data.SqlClient;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;
using NServiceBus;
using NServiceBusEndpoint.Infrastructure;
using Serilog;
using System;
using System.IO;
using System.Threading.Tasks;

namespace NServiceBusEndpoint
{
    static class Program
    {
        private const string EndpointName = "NServiceBusEndpoint";

        public static int Main(string[] args)
        {
            var configuration = GetConfiguration();
            Log.Logger = configuration.CreateSerilogLogger(EndpointName);
            ConfigureNServiceBusLogging();

            try
            {
                Log.Information("Configuring web host ({ApplicationContext})...", EndpointName);
                var host = CreateHostBuilder(args, configuration)
                    .Build();

                host.MigrateDbContext<ApplicationDbContext>((_, __) => { });

                Log.Information("Starting web host ({ApplicationContext})...", EndpointName);
                host.Run();

                return 0;
            }
            catch (Exception ex)
            {
                Log.Fatal(ex, "Program terminated unexpectedly ({ApplicationContext})!", EndpointName);
                return 1;
            }
            finally
            {
                Log.CloseAndFlush();
            }
        }

        static IHostBuilder CreateHostBuilder(string[] args, IConfiguration configuration)
        {
            var connection = @"Data Source=sqldb;Database=Messaging;User ID=sa;Password=P@ssw0rd!#;Max Pool Size=100;Trust Server Certificate=True";

            return Host.CreateDefaultBuilder(args)
                .UseConsoleLifetime()
                .ConfigureAppConfiguration(x => x.AddConfiguration(configuration))
                .ConfigureLogging(logging =>
                {
                    logging.AddConsole();
                })
                .UseNServiceBus(ctx =>
                {
                    // TODO: consider moving common endpoint configuration into a shared project
                    // for use by all endpoints in the system

                    var endpointConfiguration = new EndpointConfiguration(EndpointName);

                    endpointConfiguration.UseSerialization<NewtonsoftSerializer>();

                    endpointConfiguration.DefineCriticalErrorAction(OnCriticalError);

                    var transport = endpointConfiguration.UseTransport<SqlServerTransport>();
                    transport.ConnectionString(connection);
                    transport.DefaultSchema("dbo");
                    transport.UseSchemaForQueue("error", "dbo");
                    transport.UseSchemaForQueue("audit", "dbo");

                    var subscriptions = transport.SubscriptionSettings();
                    subscriptions.DisableSubscriptionCache();

                    subscriptions.SubscriptionTableName(
                        tableName: "Subscriptions",
                        schemaName: "dbo");

                    var persistence = endpointConfiguration.UsePersistence<SqlPersistence>();
                    persistence.ConnectionBuilder(
                        connectionBuilder: () =>
                        {
                            return new SqlConnection(connection);
                        });
                    var dialect = persistence.SqlDialect<SqlDialect.MsSqlServer>();
                    dialect.Schema(ApplicationDbContext.DefaultSchema);
                    persistence.TablePrefix("");

                    endpointConfiguration.EnableOutbox();

                    endpointConfiguration.EnableInstallers();

                    return endpointConfiguration;
                })
                .UseSerilog()
                .ConfigureServices(services =>
                {
                    services.AddDbContext<ApplicationDbContext>(options =>
                           {
                               options.UseSqlServer(connection,
                                   sqlServerOptionsAction: sqlOptions =>
                                   {
                                       sqlOptions.MigrationsAssembly(typeof(Program).Assembly.GetName().Name);
                                       sqlOptions.EnableRetryOnFailure(maxRetryCount: 10, maxRetryDelay: TimeSpan.FromSeconds(30), errorNumbersToAdd: null);
                                   });
                           });
                });
        }

        static async Task OnCriticalError(ICriticalErrorContext context)
        {
            try
            {
                await context.Stop();
            }
            finally
            {
                FailFast($"Critical error, shutting down: {context.Error}", context.Exception);
            }
        }

        static void FailFast(string message, Exception exception)
        {
            try
            {
                Log.Fatal(message, exception);
                Log.CloseAndFlush();
            }
            finally
            {
                Environment.FailFast(message, exception);
            }
        }

        static IConfiguration GetConfiguration()
        {
            var builder = new ConfigurationBuilder()
                .SetBasePath(Directory.GetCurrentDirectory())
                .AddJsonFile("appsettings.json", optional: false, reloadOnChange: true)
                .AddEnvironmentVariables();

            return builder.Build();
        }

        static Serilog.ILogger CreateSerilogLogger(this IConfiguration configuration, string applicationContext)
        {
            string logstashUrl = configuration["Serilog:LogstashUrl"];

            return new Serilog.LoggerConfiguration()
                .MinimumLevel.Verbose()
                .Enrich.WithProperty("ApplicationContext", applicationContext)
                .Enrich.FromLogContext()
                .WriteTo.Console()
                .WriteTo.Http(string.IsNullOrWhiteSpace(logstashUrl) ? "http://logstash:8080" : logstashUrl, null)
                .ReadFrom.Configuration(configuration)
                .CreateLogger();
        }
        
        static void ConfigureNServiceBusLogging()
        {
            var extensionsLoggerFactory = new Serilog.Extensions.Logging.SerilogLoggerFactory();
            var nservicebusLoggerFactory = new NServiceBus.Extensions.Logging.ExtensionsLoggerFactory(extensionsLoggerFactory);
            NServiceBus.Logging.LogManager.UseFactory(nservicebusLoggerFactory);
        }
    }
}
````

- 'appsettings.json'
````json
{
  "Serilog": {
    "LogstashUrl": null,
    "MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Microsoft": "Warning",
        "Microsoft.Hosting.Lifetime": "Information",
        "System": "Warning"
      }
    }
  }
}
````

## Umbau des Projektes auf .NET 6.0

Wir schreiben das Jahr 2022 und da wir in dem Projekt als Zielframework .NET 6.0 einsetzen, können und wollen wir auch von den neuesten Änderungen wie z.B. der Minimal-API profitieren und das Projekt entsprechend modifizieren.

Bevor wir das Projekt also weiter ergänzen und verbessern, macht es Sinn, dies zunächst durchzuführen.
Dazu führen wir die u.a. Schritte aus. 
1. Verwendung von global usings
    1. Erstellen einer `GlobalUsings.cs`

       Einfach eine neue Codedatei `GlobalUsings.cs` dem Projekt hinzufügen
    1. Ersetzen der using-Anweisungen aus Program.cs

       Hierzu einfach die using-Anweisungen aus `Program.cs` ausschneiden und in `GlobalUsings.cs` einfügen. Anschließend das `global` Keyword vor jeder using-Anweisung einfügen.
    1. Erweitern der global using Anweisungen um:
      
       - `Microsoft.EntityFrameworkCore.Design`
1. Refactoring der `Program.cs`
    1. Entfernen der namespace-Anweisung

    Die namespace-Anweisung und die dazugehörigen Klammern entfernen und die Codedatei neu formatieren.
    1. Deklaration der Klasse `Program` partial ändern

    Dazu die Deklaration entsprechend von `static` auf `partial` abändern.
    1. Herauslösen der Methoden aus der Klasse `Program`
        1. Methode `Main`
            - Inhalt aus der Methode `Main` kopieren und an den Anfang der Datei einfügen
            - Löschen der Methode `Main`
        1. Methode `GetConfiguration`
            - Methode komplett vor die Klasse `Program` verschieben
            - Methode nicht mehr als statisch deklarieren
        1. Methode `CreateSerilogLogger`
            - Methode komplett vor die Klasse `Program` verschieben
            - `this` Keyword aus Parameterliste entfernen
            - Methode nicht mehr als statisch deklarieren
            - Aufruf anpassen
                ````csharp
                Log.Logger = CreateSerilogLogger(configuration, EndpointName);
                ````
        1. Methode 'ConfigureNServiceBusLogging'
            - Methode komplett vor die Klasse 'Program' verschieben
            - Methode nicht mehr als statisch deklarieren
        1. Methode 'CreateHostBuilder'
            - Methode komplett vor die Klasse 'Program' verschieben
            - Methode nicht mehr als statisch deklarieren
        1. Methode 'OnCriticalError'
            - Methode komplett vor die Klasse 'Program' verschieben
            - Methode nicht mehr als statisch deklarieren
        1. Methode 'Fail'
            - Methode komplett vor die Klasse 'Program' verschieben
            - Methode nicht mehr als statisch deklarieren

1. Anpassungen in ApplicationDbContext.cs
    1. Entfernen der using-Anweisungen
    1. Umstellung auf dateibezogenen Namensraum

1. Anpassungen in ApplicationDbContextDesignFactory.cs
    1. Entfernen der using-Anweisungen
    1. Umstellung auf dateibezogenen Namensraum

Hier die schlussendlich die Code-Dateien im Gesamten zum Vergleich:
- `GlobalUsings.cs`
````csharp
global using Microsoft.AspNetCore.Hosting;
global using Microsoft.Data.SqlClient;
global using Microsoft.EntityFrameworkCore;
global using Microsoft.EntityFrameworkCore.Design;
global using Microsoft.Extensions.Configuration;
global using Microsoft.Extensions.DependencyInjection;
global using Microsoft.Extensions.Hosting;
global using Microsoft.Extensions.Logging;
global using NServiceBus;
global using NServiceBusEndpoint.Infrastructure;
global using Serilog;
global using System;
global using System.IO;
global using System.Threading.Tasks;
````

- `Program.cs`
````csharp
var configuration = GetConfiguration();
Log.Logger = CreateSerilogLogger(configuration, EndpointName);
ConfigureNServiceBusLogging();

try
{
    Log.Information("Configuring web host ({ApplicationContext})...", EndpointName);
    var host = CreateHostBuilder(args, configuration)
        .Build();

    host.MigrateDbContext<ApplicationDbContext>((_, __) => { });

    Log.Information("Starting web host ({ApplicationContext})...", EndpointName);
    host.Run();

    return 0;
}
catch (Exception ex)
{
    Log.Fatal(ex, "Program terminated unexpectedly ({ApplicationContext})!", EndpointName);
    return 1;
}
finally
{
    Log.CloseAndFlush();
}

IConfiguration GetConfiguration()
{
    var builder = new ConfigurationBuilder()
        .SetBasePath(Directory.GetCurrentDirectory())
        .AddJsonFile("appsettings.json", optional: false, reloadOnChange: true)
        .AddEnvironmentVariables();

    return builder.Build();
}

Serilog.ILogger CreateSerilogLogger(IConfiguration configuration, string applicationContext)
{
    string logstashUrl = configuration["Serilog:LogstashUrl"];

    return new Serilog.LoggerConfiguration()
        .MinimumLevel.Verbose()
        .Enrich.WithProperty("ApplicationContext", applicationContext)
        .Enrich.FromLogContext()
        .WriteTo.Console()
        .WriteTo.Http(string.IsNullOrWhiteSpace(logstashUrl) ? "http://logstash:8080" : logstashUrl, null)
        .ReadFrom.Configuration(configuration)
        .CreateLogger();
}

void ConfigureNServiceBusLogging()
{
    var extensionsLoggerFactory = new Serilog.Extensions.Logging.SerilogLoggerFactory();
    var nservicebusLoggerFactory = new NServiceBus.Extensions.Logging.ExtensionsLoggerFactory(extensionsLoggerFactory);
    NServiceBus.Logging.LogManager.UseFactory(nservicebusLoggerFactory);
}

IHostBuilder CreateHostBuilder(string[] args, IConfiguration configuration)
{
    var connection = @"Data Source=sqldb;Database=Messaging;User ID=sa;Password=P@ssw0rd!#;Max Pool Size=100;Trust Server Certificate=True";

    return Host.CreateDefaultBuilder(args)
        .UseConsoleLifetime()
        .ConfigureAppConfiguration(x => x.AddConfiguration(configuration))
        .ConfigureLogging(logging =>
        {
            logging.AddConsole();
        })
        .UseNServiceBus(ctx =>
        {
            // TODO: consider moving common endpoint configuration into a shared project
            // for use by all endpoints in the system

            var endpointConfiguration = new EndpointConfiguration(EndpointName);

            endpointConfiguration.UseSerialization<NewtonsoftSerializer>();

            endpointConfiguration.DefineCriticalErrorAction(OnCriticalError);

            var transport = endpointConfiguration.UseTransport<SqlServerTransport>();
            transport.ConnectionString(connection);
            transport.DefaultSchema("dbo");
            transport.UseSchemaForQueue("error", "dbo");
            transport.UseSchemaForQueue("audit", "dbo");

            var subscriptions = transport.SubscriptionSettings();
            subscriptions.DisableSubscriptionCache();

            subscriptions.SubscriptionTableName(
                tableName: "Subscriptions",
                schemaName: "dbo");

            var persistence = endpointConfiguration.UsePersistence<SqlPersistence>();
            persistence.ConnectionBuilder(
                connectionBuilder: () =>
                {
                    return new SqlConnection(connection);
                });
            var dialect = persistence.SqlDialect<SqlDialect.MsSqlServer>();
            dialect.Schema(ApplicationDbContext.DefaultSchema);
            persistence.TablePrefix("");

            endpointConfiguration.EnableOutbox();

            endpointConfiguration.EnableInstallers();

            return endpointConfiguration;
        })
        .UseSerilog()
        .ConfigureServices(services =>
        {
            services.AddDbContext<ApplicationDbContext>(options =>
            {
                options.UseSqlServer(connection,
                        sqlServerOptionsAction: sqlOptions =>
                           {
                               sqlOptions.MigrationsAssembly(typeof(Program).Assembly.GetName().Name);
                               sqlOptions.EnableRetryOnFailure(maxRetryCount: 10, maxRetryDelay: TimeSpan.FromSeconds(30), errorNumbersToAdd: null);
                           });
            });
        });
}

async Task OnCriticalError(ICriticalErrorContext context)
{
    try
    {
        await context.Stop();
    }
    finally
    {
        FailFast($"Critical error, shutting down: {context.Error}", context.Exception);
    }
}

void FailFast(string message, Exception exception)
{
    try
    {
        Log.Fatal(message, exception);
        Log.CloseAndFlush();
    }
    finally
    {
        Environment.FailFast(message, exception);
    }
}

public partial class Program
{
    private const string EndpointName = "NServiceBusEndpoint";
}
````

- `ApplicationDbContext`
````csharp
namespace NServiceBusEndpoint.Infrastructure;

public class ApplicationDbContext : DbContext
{
    public const string DefaultSchema = "NServiceBusEndpoint";

    public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options) : base(options)
    {
    }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.HasDefaultSchema(DefaultSchema);
    }
}
````

- `ApplicationDbContextDesignFactory.cs`
````csharp
namespace NServiceBusEndpoint.Infrastructure;

public class ApplicationDbContextDesignFactory : IDesignTimeDbContextFactory<ApplicationDbContext>
{
    public ApplicationDbContext CreateDbContext(string[] args)
    {
        var optionsBuilder = new DbContextOptionsBuilder<ApplicationDbContext>()
            .UseSqlServer("Server=.;Initial Catalog=Messaging;Integrated Security=True");

        return new ApplicationDbContext(optionsBuilder.Options);
    }       
}
````

> Anmerkung: Die Datei `HostExtensions.cs` passen wir in diesem Schritt noch nicht an, da wir in einem der nächsten Schritte diese in ein eigenständiges Projekt auslagern. 

## Refactorings

### Auslagern der HostExtensions als eigenständigen Building-Block

Dir Erweiterungsmethode für das Ausführen der Migration beim Anwendungsstart `MigrateDbContext` ist bereits so geschrieben, dass diese Wiederverwendbar auch in anderen Endpunkten und Projekten ist. Wie lagern diese, um Code-Duplikation in Zukunft zu vermeiden, deshalb in ein extra Projekt aus.
Hierauf können dann andere Endpunkte und Projekte innerhalb unserer Servicegrenze verweisen.

> Hinweis: Da jeder Microservice in sich autonom sein soll, ist es keine gute Idee, den Code über Servicegrenzen hinweg zu teilen. 
Änderungen an dem Code würden sich dann direkt auf andere Services auswirken. Wenn man die Funktionalität über die Servicegrenze hinaus wiederverwenden möchte, sollte dies über die Bereitstellung eines separaten NuGet-Paketes erfolgen. Dieses kann entsprechend eigenständig weiterentwickelt und versioniert werden und es kann dann für jeden Service entschieden werden, ob man z.B. auf eine neuere Version aktualisiert.

Um die Funktionalität auszulagern gehen wir wie folgt vor:
1. Erstellen eines Unterordners `BuildingBlocks` im Ordner `src`
1. Erstellen einer neuen Klassenbibliothek (net60) im neu erstellten Ordner mit dem Namen `Hosting.Customization`
    - Hinzufügen folgender Paketreferenzen:
        - `Microsoft.Data.SqlClient`
        - `Microsoft.EntwityFrameworkCore`
        - `Microsoft.EntityFrameworkCore.SqlServer`
        - `Polly`
    - Erstellen einer `GlobalUsings.cs` for folgendem Inhalt:
    ````csharp'
    global using Microsoft.Data.SqlClient;
    global using Microsoft.EntityFrameworkCore;
    global using Microsoft.Extensions.DependencyInjection;
    global using Microsoft.Extensions.Logging;
    global using Polly;
    ````
    - Kopieren der `Hosting.Extensions.cs` in unser neues Projekt `Hosting.Customization`
    - Anpassen der `Hosting.Extensions.cs`
    ````csharp
    namespace Microsoft.Extensions.Hosting
    {
        public static class HostExtensions
        {
            public static IHost MigrateDbContext<TContext>(this IHost webHost, Action<TContext, IServiceProvider> seeder) where TContext : DbContext
            {
                using (var scope = webHost.Services.CreateScope())
                {
                    var services = scope.ServiceProvider;

                    var logger = services.GetRequiredService<ILogger<TContext>>();

                    var context = services.GetRequiredService<TContext>();

                    try
                    {
                        logger.LogInformation("Migrating database associated with context {DbContextName}", typeof(TContext).Name);

                        var retry = Policy.Handle<SqlException>()
                            .WaitAndRetry(new TimeSpan[]
                        {
                            TimeSpan.FromSeconds(3),
                            TimeSpan.FromSeconds(5),
                            TimeSpan.FromSeconds(8),
                        });

                        retry.Execute(() => InvokeSeeder(seeder, context, services));

                        logger.LogInformation("Migrated database associated with context {DbContextName}", typeof(TContext).Name);
                    }
                    catch (Exception ex)
                    {
                        logger.LogError(ex, "An error occurred while migrating the database used on context {DbContextName}", typeof(TContext).Name);
                    }
                }

                return webHost;
            }

            private static void InvokeSeeder<TContext>(Action<TContext, IServiceProvider> seeder, TContext context, IServiceProvider services)
                where TContext : DbContext
            {
                context.Database.Migrate();
                seeder(context, services);
            }
        }
    }
    ````
    - Löschen der Datei `Class1.cs`
1. Anpassen des Endpunkt-Projektes an unsere Änderungen
    - Löschen der `Hosting.Extensions.cs` im Endpunkt-Projekt `NServiceBusEndpoint`
    - Entfernen von der `global using` Anweisung von `Microsoft.AspNetCore.Hosting` aus `GlobalUsings.cs`
    - Entfernen der Paketreferenz auf `Microsoft.Data.SqlClient`
    - Entfernen der Paketreferenz auf `Polly`
    - Verweis auf unsere Klassenbibliothek `Hosting.Customization` hinzufügen

> Anmerkung: Durch die o.a. Änderungen haben wir auch den Namensraum unserer Eweiterunghsmethode angepasst. Diese ist jetzt im gleichen Namenraum `Microsoft.Hosting.Extensions` wie das Interface `IHost`. Das ist sinnvoll, da die Erweiterungsmethode wenn man auf das Projekt verweist dann direkt verwendet werden kann - ohne extra einen Namensraum aufzunehmen - und über IntelliSense auch angezeigt wird.

### Verbindungszeichenfolge konfigurierbar

Die Verbindungszeichenfolge ist derzeit noch kodiert. Mit den folgen den Schritten werden wir diese aus der Konfiguration auslesen:
- Definieren einer Konstanten für den Namen der Verbindungszeichenfolge
    Dazu erweitern wir die Klasse `Program` un eine Kontante
    ````csharp
    private const string TransportConnectionStringName = "ServiceBus";
    ````
- Auslesen und Verwenden der Verbindungszeichenfolge
    Für den Transport sowie die Persistenz setzen wir die konfigurierbare Verbindungszeichenfolge
    ````csharp
    transport.ConnectionString(configuration.GetConnectionString(TransportConnectionStringName));
    ...
    return new SqlConnection(configuration.GetConnectionString(TransportConnectionStringName));
    ````   
### Auslagern der Endpunktkonfiguration

Um die Endpunktkonfiguration auszulagern, erweitern wir unsere Building-Blocks. Dazu erstellen wir uns zunächst zwei neue Projekte vom Typ `Klassenbibliothek`.
Hintergrund warum wir zwei Klassenbibliotheken erstellen ist, dass wir alle allgemeinen Konfigurationsschritte für den Endpunkt zusammenfassen, die Konfiguration des Transportes und der Persistenz jedoch in eine technisch spezifische Klassenbibliothek verpacken. In unserem Fall also in eine Bibliothek die die Konfiguration des Transportes und der Persistenz für den Sql-Server beinhaltet.
Somit erreichen wir eine bessere Wiederverwendbarkeit und Erweiterbarkeit der Bibliotheken und können in unseren Projekten nur auf die notwendigen Pakete verweisen. Würde man z.B. das Ganze um eine gemeinsame Konfiguration für Rabbit-MQ ergänzen wollen, würde eine Biblithek dazu führen, dass man die Pakete für den Sql-Server und für Rabbit-MQ einbinden müsste, obwohl effektiv nur die Pakete für einen Transport benötigt würden.

Wir erstellen uns also im Order `BuildingBlocks` zwei neue Klassenbibliothen für `net60`:
- `NServiceBus.Customization` für die allgemeinen Konfigurationsbelange
- `NServiceBus.Customization.SqlServer` für die Sql-Server spezifische Konfiguration.

Codedateien für die Bibliothek `NServiceBus.Customization`:
- `EndpointConfigurationExtensions.cs`
````csharp
namespace NServiceBus;

public static class EndpointConfigurationExtensions
{
    public static EndpointConfiguration WithDefaults(this EndpointConfiguration endpointConfiguration)
    {
        endpointConfiguration.UseSerialization<NewtonsoftSerializer>();

        endpointConfiguration.EnableOutbox();

        endpointConfiguration.EnableInstallers();

        return endpointConfiguration;
    }

    public static EndpointConfiguration FailFastOnCriticalError(this EndpointConfiguration endpointConfiguration, Action<string, Exception> callback)
    {
        endpointConfiguration.DefineCriticalErrorAction(ctx => OnCriticalError(ctx, callback));

        return endpointConfiguration;
    }

    private static async Task OnCriticalError(ICriticalErrorContext context, Action<string, Exception> callback)
    {
        try
        {
            await context.Stop();
        }
        finally
        {
            FailFast($"Critical error, shutting down: {context.Error}", context.Exception, callback);
        }
    }

    private static void FailFast(string message, Exception exception, Action<string, Exception> callback)
    {
        try
        {
            callback?.Invoke(message, exception);
        }
        finally
        {
            Environment.FailFast(message, exception);
        }
    }
}
````
- `EndpointConfigurationBuilder.cs`
````csharp
namespace NServiceBus;

public class EndpointConfigurationBuilder
{
    public static EndpointConfiguration Configure(string endpointName)
    {
        var endpointConfiguration = new EndpointConfiguration(endpointName);

        return endpointConfiguration;
    }
}
````
Zudem verweisen wir auf die Pakete:
 - `Microsoft.Extensions.Logging.Abstractions` 
 - `NServiceBus`
 - `NServiceBus.Newtonsoft.Json`

Die Klasse `EndpointConfigurationBuilder` stellt für uns den Einstieg in die Fluent-API bereit mit der wir unsere Konfiguration des Endpunktes starten.
Siehe `Program.cs` unten.

Codedateien für die Bibliothek `NServiceBus.Customization.SqlServer`:
- `GlobalUsings.cs`
````csharp
global using Microsoft.Data.SqlClient;
````
- `EndpointConfigurationExtensions`
````csharp
namespace NServiceBus;

public static class EndpointConfigurationExtensions
{
    public static EndpointConfiguration UseSqlServer(this EndpointConfiguration endpointConfiguration,
        string connectionString, string schemaName)
    {
        var transport = endpointConfiguration.UseTransport<SqlServerTransport>();
        transport.ConnectionString(connectionString);
        transport.DefaultSchema("dbo");
        transport.UseSchemaForQueue("error", "dbo");
        transport.UseSchemaForQueue("audit", "dbo");

        var subscriptions = transport.SubscriptionSettings();
        subscriptions.DisableSubscriptionCache();

        subscriptions.SubscriptionTableName(
            tableName: "Subscriptions",
            schemaName: "dbo");

        var persistence = endpointConfiguration.UsePersistence<SqlPersistence>();
        persistence.ConnectionBuilder(
            connectionBuilder: () => new SqlConnection(connectionString));
        var dialect = persistence.SqlDialect<SqlDialect.MsSqlServer>();
        dialect.Schema(schemaName);
        persistence.TablePrefix("");

        return endpointConfiguration;
    }
}
````
Zudem verweisen wir auf die Pakete:
 - `Microsoft.Data-SqlClient`
 - `NServiceBus`
 - `NServiceBus.Persistence.Sql`
 - `NServiceBus.Transport.SqlServer`

Danach müssen wir noch die `Program.cs`entsprechend dahingehend anpassen, dass sie unsere Fluent-API nutzt um den Endpunkt zu konfigurieren.
Dazu ändern für den Aufruf wie folgt ab:
````csharp
        .UseNServiceBus(ctx =>
        {
            var endpointConfiguration = EndpointConfigurationBuilder.Configure(EndpointName)
                .WithDefaults()
                .FailFastOnCriticalError((msg, ex) =>
                {
                    Log.Fatal(msg, ex);
                    Log.CloseAndFlush();
                })
                .UseSqlServer(configuration.GetConnectionString(TransportConnectionStringName),
                    schemaName: ApplicationDbContext.DefaultSchema);

            return endpointConfiguration;
        })
````

Aus unserem Endpunkt-Projekt können wir folgende Verweise entfernen:
- `NServiceBus.Newtonsoft.Json`
- `NServiceBus.Persistence.Sql`
- `NServiceBus.Transport.SqlServer`

Somit ist aus das erste und letzte offene `TODO: consider moving common endpoint configuration into a shared project` erledigt.

## Ergänzungen

### Health-Checks

Wir wollen nun den Zustand unseres Endpunkts überwachen können. Dazu werden wir Health Checks verwenden.

[Asp Core Health Checks](https://docs.microsoft.com/en-us/aspnet/core/host-and-deploy/health-checks?view=aspnetcore-6.0)

Zunächst werden wir hierfür einen Container verwenden der eine Übersichtsseite zur Verfügung stellt. Dieser ist bereits in einem Template:
[WiesenwischerTemplates](https://www.nuget.org/packages/WiesenwischerTemplates)
vorbereitet.

Das Template installieren wir mit über die Konsole mit dem Befehl:

````
dotnet new -i WiesenwischerTemplates
````

Mit dem Befehl 
````
dotnet new healthmonitor -h
````
können wir uns eine Hilfe zum Template für den health monitor anschauen.
Das Template kann mit Parametern verwendet werden. Wir verwenden jedoch den Standard ohne Parameter

Hierzu öffnen wir eine Konsole und navigieren zu dem Pfad: `src\Microservices-Templates` und führen dort folgenden Befehl aus:

````
dotnet new healthmonitor
````

Anschließend binden wir das neu erstellte Projekt das nun unter `src\Microservices-Templates\ITOps.HealthMonitor\ITOps.HealthMonitor.csproj` liegt in die Solution ein.

Dieses Template stellt eine `docker-compose.healthmonitor.yml` Datei zur Verfügung.
Wir kopieren hieraus die Einstellungen in die Docker Dateien welche anschließend folgendermaßen aussehen sollten:

`docker-compose.yml` 

````
version: '3.8'

services:
  sqldb:
    image: "mcr.microsoft.com/mssql/server"

  nservicebusendpoint:
    image: ${DOCKER_REGISTRY-}nservicebusendpoint
    build:
      context: .
      dockerfile: NServiceBusEndpoint/Dockerfile
    depends_on:
      - sqldb

  itops.healthmonitor:
    image: ${DOCKER_REGISTRY-}itopshealthmonitor
    build:
      context: .
      dockerfile: ITOps.HealthMonitor/Dockerfile
````

`docker-compose.override.yml`

````
version: '3.8'

services:
  sqldb:
    ports:
      - "1533:1433"
    environment:
      SA_PASSWORD: "P@ssw0rd!#"
      ACCEPT_EULA: "Y"

  nservicebusendpoint:
    environment:
      - DOTNET_ENVIRONMENT=Development
      - ConnectionStrings__ServiceBus=Data Source=sqldb;Database=Messaging;User ID=sa;Password=P@ssw0rd!#;Max Pool Size=100;Trust Server Certificate=True
      - ServiceBusTimeToWaitBeforeTriggeringCircuitBreaker=120

  itops.healthmonitor:
    ports:
      - "5100:80"
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
      - ASPNETCORE_URLS=http://0.0.0.0:80
````
>ACHTUNG: Der Pfad zum Dockerfile wurde hier angepasst!
 
Anschließend löschen wir die `docker-compose.healthmonitor.yml` Datei

Nachdem wir die Compose Datei aus Visual Studio gestarted haben können wir unter der Adresse

http://localhost:5100/ die Oberfläche aufrufen wo künftig die Statuse unserer Container angezeigt werden sollen.

Unter der URL:
https://github.com/Xabaril/AspNetCore.Diagnostics.HealthChecks
sind einige Asp Core Health Checks  Pakete zu finden.

In der Package-Manger Console wählen wir ggf. das Default Project: NServiceBusEndpoint aus und führen folgenden Befehle aus:

````
Install-Package AspNetCore.HealthChecks.SqlServer
Install-Package AspNetCore.HealthChecks.UI.Client
````

oder alternativ fügen wir der `NServiceBusEndpoint.cs` folgendes hinzu:

````
<PackageReference Include="AspNetCore.HealthChecks.SqlServer" Version="6.0.2" />
<PackageReference Include="AspNetCore.HealthChecks.UI.Client" Version="6.0.5" />
````

Dann erstellen wir uns einen Ordner `Extensions` und legen dort die Datei:  `ServiceCollectionExtensions.cs` an die folgendes beinhalten soll:

````csharpusing Microsoft.Extensions.Diagnostics.HealthChecks;

namespace NServiceBusEndpoint.Extensions
{
    public static class ServiceCollectionExtensions
    {
        public static IServiceCollection AddCustomHealthChecks(this IServiceCollection services, string connectionString)
        {
            var hcBuilder = services.AddHealthChecks();

            hcBuilder.AddCheck("self", () => HealthCheckResult.Healthy(), new[] { "liveness" });
            hcBuilder.AddCheck("servicebus", () => Program.ServiceBusState, new[] { "messaging", "nservicebus" });

            hcBuilder
                .AddSqlServer(connectionString,
                    name: "database",
                    tags: new [] { "data", "sqldb" });

            return services;
        }
    }
}
````

Dannach legen wir eine `Startup.cs` im Hauptordner des Enpunktes an. Diese sieht folgendermaßen aus

````csharp
using HealthChecks.UI.Client;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Diagnostics.HealthChecks;
using NServiceBusEndpoint.Extensions;

namespace NServiceBusEndpoint
{
    public class Startup
    {
        public Startup(IConfiguration configuration)
        {
            Configuration = configuration;
        }

        public IConfiguration Configuration { get; }

        // This method gets called by the runtime. Use this method to add services to the container.
        public void ConfigureServices(IServiceCollection services)
        {
            services.AddDbContext<ApplicationDbContext>(options =>
            {
                options.UseSqlServer(Configuration.GetConnectionString(Program.TransportConnectionStringName),
                    sqlServerOptionsAction: sqlOptions =>
                    {
                        sqlOptions.MigrationsAssembly(typeof(Startup).Assembly.GetName().Name);
                        sqlOptions.EnableRetryOnFailure(maxRetryCount: 10, maxRetryDelay: TimeSpan.FromSeconds(30), errorNumbersToAdd: null);
                    });
            });

            services.AddControllers();

            services.AddCustomHealthChecks(Configuration.GetConnectionString(Program.TransportConnectionStringName));
        }

        // This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
        public void Configure(IApplicationBuilder app)
        {
            app.UseRouting();

            app.UseEndpoints(endpoints =>
            {
                endpoints.MapHealthChecks("/hc", new HealthCheckOptions()
                {
                    Predicate = _ => true,
                    ResponseWriter = UIResponseWriter.WriteHealthCheckUIResponse
                });
                endpoints.MapHealthChecks("/liveness", new HealthCheckOptions
                {
                    Predicate = r => r.Name.Contains("self")
                });

                endpoints.MapDefaultControllerRoute();
            });
        }
    }
}
````

In der `Program.cs` entfernen wir die Methode ConfigureServices da dies nun in der `Startup.cs` aufgerufen wird.
Die Eigenschaft: TransportConnectionStringName machen wir öffentlich und direkt nach CreateDefaultBuilder(args) ergänzen wir um:

````csharp
.ConfigureWebHostDefaults(builder =>
{
    builder.UseStartup<Startup>();
})
````

Ergänzen der `Program.cs` um das Feld ServiceBusState

````csharp
public partial class Program
{
    public static HealthCheckResult ServiceBusState { get; private set; }
````

sowie in der try Methode vor host.Run()

````csharp
   ServiceBusState = HealthCheckResult.Healthy();
````

damit die `Startup.cs` aufgerufen wird.

Nun tragen wir in der `docker-compose.override.yml` den Health Check für unseren Endpunkt ein:

````
  itops.healthmonitor:
    ports:
      - "5100:80"
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
      - ASPNETCORE_URLS=http://0.0.0.0:80
      - HealthChecksUI__HealthChecks__0__Name=NServiceBus server health check
      - HealthChecksUI__HealthChecks__0__Uri=http://nservicebusendpoint/hc
````

Wenn wir anschließend die Compose Datei debuggen sollte der Health Check für unseren Endpunkt zu sehen sein.

### Testen der Health checks

Datenbank offline nehmen:

Management Studio:
Server name: host.docker.internal,1533
Authentication: Sql Server Authentication
Login: sa
Password <Taken from `docker-compose.override.yml`>

### Nachrichtenkonfiguration

#### Message-Conventions

Generell gibt es zwei spezielle Arten von Nachrichten, die wir gesondert betrachten:
- `Commands`
- `Events`

Diese unterscheiden sich in der Verwendung für folgt:
Command | Event
-- | --
Verwendet um eine Anfrage für eine durchzuführende Aktion zu machen. | Verwendet um zu kommunizieren das eine Aktion durchgeführt wurde.
Hat einen logischen Besitzer. | Hat einen logischen Besitzer.
Sollte an den logischen Besitzer gesendet werden. | Sollte von dem logischen Besitzer veröffentlicht (publish) werden.
Kann nicht veröffentlicht werden (publish). | Kann nicht gesendet werden (send).
Kann nicht abonniert werden (subscribe). | Kann abonniert werden (subscribe).
Ein logischer Empfänger | Ein oder auch mehrere logische Empänger

> Hinweis: In einem Request/Response Szenario sind diese als normale Nachrichten zu definieren. Also stellen weder ein Command noch Event dar.

NServiceBus will mit seiner Infrastruktur Best Practices für nachrichtenbasierte Systeme durchsetzen und prüft deshalb in den zugrundeliegenden Funtionen, ob diese eingehalten werden. So kann z.B. ein Event nur gepublished werden und nicht gesendet. Bei einem Command ist dies genau andersherum.
Genauer Details zu den Vorausssetzugnen und prüfen sind [hier](https://docs.particular.net/nservicebus/messaging/messages-events-commands#validation) sind finden.
Damit dies funktioniert müssen die Nachrichten entsprechend identifiziert werden können.
Dies ist einmal durch die Verwendundung so genannter Marker Interfaces möglich (ICommand, IEvent, IMessage), und einmal über festgelegte Konventionen.
Letzteres ermöglicht uns, unsere Nachrichten in Assemblies zu definieren ohne auf NServiceBus zu verweisen (was insbesonderde beim Domain Driven Design unsere Domäne frei von Infrastrukturbelangen hält).

> Anmerkung: Man kann das Erzwingen der Best Practices auch ganz deaktivieren. Wir wollen uns aber an diese Vorgaben halten.

Dazu legen wir fest, dass alle Commands in einem Namensraum liegen, der mit 'Commands' endet und alle Events mit 'Events'.
Für alle anderen Nachrichten (z.B. für Request/Response) wird festgelegt, dass deren Namensraum der auf 'Messages' endet.

Dies erfolgt über folgenden Code-Ausschnitt:
````csharp
var conventions = endpointConfiguration.Conventions();
conventions.DefiningCommandsAs(t => t.Namespace != null && t.Namespace.EndsWith("Commands"));
conventions.DefiningEventsAs(t => t.Namespace != null && t.Namespace.EndsWith("Events"));
conventions.DefiningMessagesAs(t => t.Namespace != null && t.Namespace.EndsWith("Messages"));
````

Dazu erweitern wir unsere gemeinsam genutzte Bibliothek `NServioceBus.Customization 'und ergänzen die Methode `WithDefaults` entsprechend.

#### Transport-Routings

Wie oben erwähnt, werden Kommandos (Commands) an einen logischen Endpunkt gesendet.
Dazu kann man an der `Send`-Methode den Namen des logischen Endpunktes angeben.
Eine bessere Möglichkeit stellt aber das Command routing auf der Transportebene dar.
Hier können Routen auf Ebene der Assembly, des Namensraum oder auch für einen bestimmten Klassentyp definiert werden.

Beispiele:
````csharp
var transport = endpointConfiguration.UseTransport<SqlServerTransport>();

var routing = transport.Routing();
routing.RouteToEndpoint(
    assembly: typeof(AcceptOrder).Assembly,
    destination: "Sales");

routing.RouteToEndpoint(
    assembly: typeof(AcceptOrder).Assembly,
    @namespace: "Sales.Messages.Commands",
    destination: "Preferred");

routing.RouteToEndpoint(
    messageType: typeof(SendOrder),
    destination: "Sales");
````

Dazu ergänzen wir unseren Building-Block erneut, um die Funktionalität über einen Callback zur Verfügung zu stellen.
Die Methode `UseSqlServer` sollte dazu wie folgt abgeändert werden:
````csharp
public static EndpointConfiguration UseSqlServer(this EndpointConfiguration endpointConfiguration,
     string connectionString, string schemaName, Action<RoutingSettings<SqlServerTransport>> configureRouting)
{
    var transport = endpointConfiguration.UseTransport<SqlServerTransport>();
    transport.ConnectionString(connectionString);
    transport.DefaultSchema("dbo");
    transport.UseSchemaForQueue("error", "dbo");
    transport.UseSchemaForQueue("audit", "dbo");

    var subscriptions = transport.SubscriptionSettings();
    subscriptions.DisableSubscriptionCache();

    subscriptions.SubscriptionTableName(
        tableName: "Subscriptions",
        schemaName: "dbo");

    var persistence = endpointConfiguration.UsePersistence<SqlPersistence>();
    persistence.ConnectionBuilder(
        connectionBuilder: () => new SqlConnection(connectionString));
    var dialect = persistence.SqlDialect<SqlDialect.MsSqlServer>();
    dialect.Schema(schemaName);
    persistence.TablePrefix("");

    var routing = transport.Routing();
    configureRouting?.Invoke(routing);

    return endpointConfiguration;
}
````

Zudem ändern wir noch die `Program.cs` um das Routing vorzubereiten:
````csharp
    .UseSqlServer(configuration.GetConnectionString(TransportConnectionStringName),
        schemaName: ApplicationDbContext.DefaultSchema,
        routing =>
        {
            // Here we configure our message routing
            // routing.RouteToEndpoint(typeof(MyMessage), "DestinationEndpointName");
            // routing.RouteToEndpoint(typeof(MyMessage).Assembly, "DestinationEndpointName");
        });
````

### Entity Framework Migrations

Siehe: [Custom Migrations History Table](https://docs.microsoft.com/en-us/ef/core/managing-schemas/migrations/history-table)

### Verschiedene Schemas je Servicegrenze

Derzeit haben wir nur die Persistenz von NServiceBus dahingehend konfiguriert, dass diese den übergebenen Schema-Namen verwendet.
Unser Transport und somit alle Transport-Tabellen verwenden noch das Schema `dbo`.
In diesem Schritt treffen wie die notwendigen Vorbereitungen, um innerhalb einer logischen Servicegrenze ein eigenes Schema zu verwenden.

Dazu konfigurieren wir als erstes einfach den Transport dahingehend um, dass auch dieser das angegebene Schema verwendet.
Die Änderung ist mit der folgenden Anpassung in der Methode `UseSqlServer` in Projekt `NServiceBus.Customization.SqlServer` erledigt:
````csharp
transport.DefaultSchema(schemaName);
````
Wenn wir allerdings jetzt Nachrichten an andere Endpunkte senden, weiß NServiceBus nichts von den verwendeten Schemas der anderen Endpunkte und kann somit die Nachrichtentabellen nicht richtig addressieren.
Damit dies funktioniert, müssen wir für diese Endpunkte jeweils das entsprechende Schema bekanntgeben.
Hierfür gibt es die Methode `UseSchemaForEndpoint` am Transport. Der Methode wird der Name des Endpunktes sowie der dazugehörige Schema-Name übergeben.

Um das Ganze ebenfalls über unserer Erweiterungsmethode dem Bootstrapping verfügbar zu machen, entscheiden wir uns der Methode einen weiteren optionalen Parameter hinzuzufügen, der es erlaubt ein Dictionary zu übergeben, welches jeweils ein Key-Value-Pair für die Angabe des Endpunkt- und Schema-Namens enthält. Für jeden Eintrag im Dictionary rufen wir dann entsprechend die Methode `UseSchemaForEndpoint` auf.
Zusammenfasssend die überarbeite Klasse `EndpointConfigurationExtensions` mit Überladung für die optionale Angabe der Mappings.
````csharp
   public static EndpointConfiguration UseSqlServer(this EndpointConfiguration endpointConfiguration,
        string connectionString, string schemaName, Action<RoutingSettings<SqlServerTransport>> configureRouting, Dictionary<string, string> endpointToSchemaMappings)
    {
        var transport = endpointConfiguration.UseTransport<SqlServerTransport>();
        transport.ConnectionString(connectionString);
        transport.DefaultSchema(schemaName);
        transport.UseSchemaForQueue("error", "dbo");
        transport.UseSchemaForQueue("audit", "dbo");

        var subscriptions = transport.SubscriptionSettings();
        subscriptions.DisableSubscriptionCache();

        subscriptions.SubscriptionTableName(
            tableName: "Subscriptions",
            schemaName: "dbo");

        var persistence = endpointConfiguration.UsePersistence<SqlPersistence>();
        persistence.ConnectionBuilder(
            connectionBuilder: () => new SqlConnection(connectionString));
        var dialect = persistence.SqlDialect<SqlDialect.MsSqlServer>();
        dialect.Schema(schemaName);
        persistence.TablePrefix("");

        var routing = transport.Routing();
        configureRouting?.Invoke(routing);

        foreach ((string endpointName, string endpointSchema) in endpointToSchemaMappings)
        {
            transport.UseSchemaForEndpoint(endpointName, endpointSchema);
        }

        return endpointConfiguration;
    }

    public static EndpointConfiguration UseSqlServer(this EndpointConfiguration endpointConfiguration,
        string connectionString, string schemaName, Action<RoutingSettings<SqlServerTransport>> configureRouting)
    {
        return endpointConfiguration.UseSqlServer(connectionString, schemaName, configureRouting,
            new Dictionary<string, string>());
    }
````

Wir passen zudem auch noch die `Program.cs`an, um den Bootstrapping-Code entsprechend für die Schema-Angaben vorzubereiten:
````csharp
    .UseSqlServer(configuration.GetConnectionString(TransportConnectionStringName),
        schemaName: ApplicationDbContext.DefaultSchema,
        routing =>
        {
            // Here we configure our message routing
            // routing.RouteToEndpoint(typeof(MyMessage), "DestinationEndpointName");
            // routing.RouteToEndpoint(typeof(MyMessage).Assembly, "DestinationEndpointName");
        },
        endpointToSchemaMappings: new Dictionary<string, string>()
        {
            // Here we configure our endpoint schema mappings
            // { "MyEndpoint1", "Schema1" },
            // { "MyEndpoint2", "Schema2 "}
        });
````
> Anmerkung: Unsere API für die Konfiguration, insbesondere der Aufruf der Methode `UseSqlServer`, wird gerade immer komplexer. Und es macht durchaus Sinn, hier über eine Verbesserung nachzudenken. Möglich ist z.B. die Aufteilung in weitere Methodenaufrufe, auf Konventionen zurückzugreifen oder Angaben aus der Konfiguration (IConfiguration) auszulesen. Dies würde aber den Rahmen des Workshops sprengen. Wir entscheiden uns deshalb an dieser Stelle für eine recht einfaches Refactoring: Anstatt immer mehr Möglichkeiten für die individuellen Fällen in dem gemeinsam verwendetzen Code vorzusehen, verwenden wir einen Callback, der die individuelle Konfiguration des Transportes ermöglicht. Das Ergebnis ist im folgenden Abschnitt [Refactoring von UseSqlServer](#refactoring-von-usesqlserver) zu sehen.

#### Refactoring von UseSqlServer

````csharp
public static EndpointConfiguration UseSqlServer(this EndpointConfiguration endpointConfiguration,
    string connectionString, string schemaName, Action<TransportExtensions<SqlServerTransport>> configureTransport)
{
    var transport = endpointConfiguration.UseTransport<SqlServerTransport>();
    transport.ConnectionString(connectionString);
    transport.DefaultSchema(schemaName);
    transport.UseSchemaForQueue("error", "dbo");
    transport.UseSchemaForQueue("audit", "dbo");

    var subscriptions = transport.SubscriptionSettings();
    subscriptions.DisableSubscriptionCache();

    subscriptions.SubscriptionTableName(
        tableName: "Subscriptions",
        schemaName: "dbo");

    var persistence = endpointConfiguration.UsePersistence<SqlPersistence>();
    persistence.ConnectionBuilder(
        connectionBuilder: () => new SqlConnection(connectionString));
    var dialect = persistence.SqlDialect<SqlDialect.MsSqlServer>();
    dialect.Schema(schemaName);
    persistence.TablePrefix("");

    configureTransport?.Invoke(transport);

    return endpointConfiguration;
}
````

Und die individuelle Konfiguration  des Transportes erfolgt dann in der `Program.cs` wie folgt:

````csharp
.UseSqlServer(configuration.GetConnectionString(TransportConnectionStringName),
    schemaName: ApplicationDbContext.DefaultSchema,
    transport =>
    {       
        // Here we configure our message routing
        // var routing = transport.Routing();
        // routing.RouteToEndpoint(typeof(MyMessage), "DestinationEndpointName");
        // routing.RouteToEndpoint(typeof(MyMessage).Assembly, "DestinationEndpointName")

        // Here we configure the schema mappings
        // transport.UseSchemaForEndpoint("MyEndpoint1", "Schema1");
    });
````

### Verbesserte Fehlerausgabe

Für eine verbesserte Fehlerausgabe fügen wir das Package `Serilog.Exceptions` und `Serilog.Exceptions.MsSqlServer` dem Project `NServiceBusEndpoint` hinzu.
[Serilog.Exceptions Seite](https://github.com/RehanSaeed/Serilog.Exceptions)

Das erste Paket ergänzt die Fehlerausgabe allgemeiner Fehler und macht sie leserlicher, während das zweite Paket verhindert dass die Sql Ausnahmen per Reflektion verabreitet werden.

Wir installieren die Pakete über die Package-Manager Konsole:

````
install-package Serilog.Exceptions
install-package Serilog.Exceptions.MsSqlServer
````

oder alternativ tragen wir direkt in die Projektdatei ein:

```
<PackageReference Include="Serilog.Exceptions" Version="8.4.0" />
<PackageReference Include="Serilog.Exceptions.MsSqlServer" Version="8.4.0" />
````

In die `GlobalUsings.cs` tragen wir ein:
````csharp
global using Serilog.Exceptions;
global using Serilog.Exceptions.Core;
global using Serilog.Exceptions.MsSqlServer.Destructurers;
````
und ergänzen die Methode `CreateSerilogLogger` in der `Program.cs`
````csharp    
.Enrich.WithExceptionDetails(new DestructuringOptionsBuilder()
    .WithDefaultDestructurers()
    .WithDestructurers(new[] { new SqlExceptionDestructurer() }))
````

### Circuit Breaker

Der Circuit Breaker ist eine Art Sicherung die ausgelöst wird wenn NServiceBus längere Zeit keine Nachrichten verarbeiten kann. (In unserem Fall also z.B. wenn die Datenbank nicht verfügbar ist)

Weitere Infos erhält man zum Beispiel hier:
[Circuit breaker Pattern](https://docs.microsoft.com/de-de/azure/architecture/patterns/circuit-breaker)

Wir passen hierfür den Aufruf in der `Program.cs` für `UseSqlServer` folgendermaßen an:

````csharp
.UseSqlServer(configuration.GetConnectionString(TransportConnectionStringName),
        schemaName: ApplicationDbContext.DefaultSchema,
        transport =>
        {
            transport.TimeToWaitBeforeTriggeringCircuitBreaker(
                TimeSpan.FromMinutes(configuration.GetValue("ServiceBusTimeToWaitBeforeTriggeringCircuitBreaker",
                    DefaultTimeInMinutesToWaitBeforeTriggeringCircuitBreaker)));
            
            // Here we configure our message routing
            // var routing = transport.Routing();
            // routing.RouteToEndpoint(typeof(MyMessage), "DestinationEndpointName");
            // routing.RouteToEndpoint(typeof(MyMessage).Assembly, "DestinationEndpointName")

            // Here we configure the schema mappings
            // transport.UseSchemaForEndpoint("MyEndpoint1", "Schema1");
        });
````
### Limit Message-Processing for Debugging

Um bei Problemen einfacher debuggen zu können kann man die Konfiguration um folgende Zeile ergänzen:
````csharp
endpointConfiguration.LimitMessageProcessingConcurrencyTo(1);
````
Dadurch werden die Nachrichten sequentiell  nacheinander abgearbeitet statt parallel.

>WARNUNG: In der Produktivumgebung sollte diese Zeile nicht verwendet werden da dadurch der Nachrichtendurchsatz verschlechtert wird.

### Pipeline-Behaviors

#### Serialization
#### Logging
#### Validation