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
