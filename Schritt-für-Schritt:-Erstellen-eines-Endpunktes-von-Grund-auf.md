## Vorbereitung

Wir beginnen damit eine leere Projektmappe in Visual Studio zu erstellen.
Anschließend erstellen wir einen neuen Endpunkt mithilfe einer von Particluar bereitgestellten Vorlage, welchen wir dann entsprechend unseren Anforderungen an einen produktionreifen Endpunkt anpassen und erweitern.

Die Installation des Templates erfolgt über das folgende Kommando:
````
dotnet new --install ParticularTemplates
````

## Erstellen einer Projektmappe und Anlegen des Projektes
### 1. Erstellen einer Projektmappe 'Microservices-Templates'
- Erstellen eines Unterverzeichnisses 'src'. 
- Starten von Visual Studio und eine neue leere Projektmappe mit dem Namen 'Microservices-Templates' anlegen.
### 2. Erstellen des Projektes für den Endpunkt und hinzufügen zur Projektmappe
````
dotnet new nsbdockercontainer --name NServiceBusEndpoint
dotnet sln add "NServiceBusEndpoint/NServiceBusEndpoint.csproj"
````
### 3. Anpassen des Zielframeworks in der Projektdatei
Als TargetFramework legen wir 'net60' fest.

### 4. Hinzufügen der Docker-Unterstützung
- Zum Hinzufügen der Docker-Unterstützung im Projektmappen-Explorer auf der Projektdatei 'NServiceBusEndpunkt' das Kontextmenü aufrufen und 
'Hinzufügen\\Docker-Unterstützung...' wählen
- Als Zielbetriebssystem 'Linux' wählen
- Die Abfrage ob die bereits vorhandene Datei 'Dockerfile' überschrieben werden soll mit 'Ja' beantworten. Somit wirddurch Visual Studio eine neue Datei erstellt, die bereits alle Anpassungen für das .NET-Framework 6.0 beinhaltet. Danach kann über 'F5' das Projekt gebaut und als Docker-Container gestartet werden.
- Ergänzen der Transportkonfiguration um 'StorageDirectory'
````csharp
transportExtensions.StorageDirectory(".learningtransport");
````
> Hinweis: Ohne die Ergänzung wird beim Starten der Anwendung wird eine Ausnahme ausgelöst, da das 'StorageDirectory' für den Transport 'LearningTransport' innerhalb des Containers nicht existiert. Dies könnten wir zunächst ignorieren, da wir in einem der nächsten Schritten, den Transport gegen einen produktionsreifen austauschen. Um dennoch die Anwendung wieder lauffähig zu gestalten, ergänzen wir die Transportkonfiguration entsprechend.
Danach ist das Projekt wieder lauffähig.

## Abarbeiten der TODOs
### 1. TODO: consider moving common endpoint configuration into a shared project
### 2. TODO: give the endpoint an appropriate name
### 3. TODO: ensure the most appropriate serializer is chosen
### 4. TODO: choose a durable transport for production
### 5. TODO: choose a durable persistence for production
### 6. TODO: create a script for deployment to production
### 7. TODO: remove this condition after choosing a transport, persistence and deployment method suitable for production
### 8. TODO: replace the license.xml file with your license file
### 9. TODO: decide if stopping the endpoint and exiting the process is the best response to a critical error
### 10. TODO: decide what kind of last resort logging is necessary & TODO: when using an external logging framework it is important to flush any pending entries prior to calling FailFast

