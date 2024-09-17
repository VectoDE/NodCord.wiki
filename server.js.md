Die server.js-Datei ist das Einstiegsskript, das den Start des Servers, der API, des Clients sowie des Bots koordiniert. Es verwaltet die verschiedenen Komponenten des Systems und sorgt dafür, dass sie ordnungsgemäß miteinander arbeiten. Im Folgenden wird die Funktionsweise der Datei detailliert erklärt.

**1. Abhängigkeiten und Konfiguration**
Umgebungsvariablen
```javascript
require('dotenv').config();
```
Die Umgebungsvariablen werden mit der Bibliothek dotenv geladen. Dies ermöglicht die Konfiguration von Umgebungswerten durch eine .env-Datei. Wichtige Variablen wie API-Port, HTTPS-Einstellungen und Datenbankverbindungen können in dieser Datei festgelegt werden.
HTTP-Modul
```javascript
const http = require('http');
```
Das native HTTP-Modul wird verwendet, um den API-Server zu starten.
Weitere Module
```javascript
const packageInfo = require('../package.json');
const { api, startApi } = require('./api/app');
const { bot, startBot } = require('./bot/index');
const { client, startClient } = require('./client/main');
const connectDB = require('./database/connectDB');
const { seedRolesIfNotExist } = require('./seeds/rolesSeed');
const { seedUsersIfNotExist } = require('./seeds/usersSeed');
const logger = require('./api/services/loggerService');
const pm2Service = require('./client/services/pm2Service');
```
packageInfo: Enthält Informationen aus der package.json-Datei, z.B. den Projektnamen und die Version.
api, bot, client: Diese Module beziehen sich auf die API, den Bot und den Client. Jedes Modul enthält sowohl die Server-Instanz als auch eine Funktion zum Starten des jeweiligen Dienstes.
connectDB: Verbindet die Anwendung mit der Datenbank.
seedRolesIfNotExist & seedUsersIfNotExist: Seed-Funktionen, die Rollen und Benutzer nur dann initialisieren, wenn sie in der Datenbank noch nicht vorhanden sind.
logger: Ein Logging-Service, der verwendet wird, um wichtige Informationen oder Fehler im System zu protokollieren.
pm2Service: Ein Service, der die Überwachung der Serverprozesse mittels PM2 übernimmt.

**2. Funktion startServer**
Die Hauptlogik des Servers ist in der Funktion startServer implementiert.

**2.1 Starten der Überwachung mit PM2**
```javascript
pm2Service.monitorComponent(api, 'API Server');
pm2Service.monitorComponent(client, 'Client Server');
```
Überwacht den Status des API- und Client-Servers. Diese Überwachung erfolgt mit PM2, einem Prozessmanager für Node.js, der den Betrieb und das Monitoring von Anwendungen vereinfacht.

**2.2 Verbindung zur Datenbank**
```javascript
await connectDB();
await seedRolesIfNotExist();
await seedUsersIfNotExist();
```
connectDB: Stellt die Verbindung zur Datenbank her.
seedRolesIfNotExist & seedUsersIfNotExist: Initialisieren Rollen und Benutzer nur dann, wenn sie in der Datenbank nicht existieren. Dies ist besonders nützlich für den Erststart der Anwendung.

**2.3 API-Server konfigurieren und starten**
```javascript
const apihttps = process.env.API_HTTPS || 'http';
const apiPort = process.env.API_PORT || 3000;
const apiBaseURL = process.env.API_BASE_URL || 'localhost';
```
Liest die Umgebungsvariablen für die Protokolle, den Port und die Basis-URL der API ein. Standardwerte werden verwendet, falls diese Variablen nicht gesetzt sind.
Produktions- und Entwicklungsumgebungen
```javascript
if (process.env.NODE_ENV === 'production') {
  http.createServer(api).listen(apiPort, () => {
    logger.info(`[HTTP] Started and running on ${apihttps}://${apiBaseURL}:${apiPort}`);
  });
} else if (process.env.NODE_ENV === 'development') {
  http.createServer(api).listen(apiPort, () => {
    logger.info(`[HTTP] Started and running on ${apihttps}://${apiBaseURL}:${apiPort}`);
  });
}
```
Die API wird in zwei Modi gestartet:
Produktionsmodus: Startet den API-Server in einer Produktivumgebung. In der Regel wird der Produktionsmodus mit einem Prozessmanager wie PM2 oder einem Webserver wie Nginx kombiniert.
Entwicklungsmodus: Startet den API-Server im Entwicklungsmodus. Hier sind häufig Debugging-Informationen aktiviert und es wird auf einem lokalen Port gearbeitet.

**2.4 Bot und Client starten**
```javascript
startBot();
startClient();
```
startBot: Startet den Bot (z.B. ein Discord- oder Telegram-Bot).
startClient: Startet den Client-Server. Dies kann beispielsweise eine Webanwendung sein, die über WebSockets oder REST API mit der API kommuniziert.

**2.5 Fehlerbehandlung**
```javascript
} catch (err) {
  logger.error('[Server] Error starting server:', err);
  process.exit(1);
}
```
Im Falle eines Fehlers beim Start des Servers wird eine Fehlermeldung ausgegeben, und der Prozess wird mit einem Fehlercode beendet.

**3. Start des Servers**
```javascript
startServer();
```
logger.info(`[Server] Starting server: ${packageInfo.name}`);
Die Funktion startServer wird aufgerufen, um den gesamten Server zu starten. Zu Beginn wird auch eine Log-Nachricht mit dem Namen der Anwendung (aus package.json) ausgegeben.


**Zusammenfassung**

Die server.js-Datei sorgt für:

Das Laden von Umgebungsvariablen und Konfigurationsdateien.
Die Verbindung zur Datenbank und Initialisierung wichtiger Daten (Rollen und Benutzer).
Den Start des API-Servers sowohl im Entwicklungs- als auch im Produktionsmodus.
Die Überwachung des API- und Client-Servers mit PM2.
Das Starten zusätzlicher Komponenten wie des Bots und des Clients.
Die Protokollierung und Behandlung von Fehlern während des Serverstarts.
Diese Datei stellt den zentralen Steuermechanismus dar, der sicherstellt, dass die verschiedenen Teile der Anwendung korrekt geladen und betrieben werden.