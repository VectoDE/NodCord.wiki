Diese Datei stellt die Hauptlogik für den Clientserver dar. Sie konfiguriert den Express-Server, setzt Middleware ein, definiert Routen und behandelt Fehler. Die Datei ermöglicht es, den Client unabhängig vom Backend zu betreiben, und sorgt für eine robuste, skalierbare Umgebung für den Frontend-Server.


**1. Abhängigkeiten und Konfiguration**

_Umgebungsvariablen laden_
```javascript
require('dotenv').config();
```
Lädt die Umgebungsvariablen aus einer .env-Datei, die zur Konfiguration der Anwendung benötigt werden, z.B. für Session-Secret, HTTPS, und die Ports des Clients.

_Benötigte Module_
```javascript
const express = require('express');
const passport = require('passport');
const fs = require('fs');
const path = require('path');
const morgan = require('morgan');
const flash = require('connect-flash');
const cookieParser = require('cookie-parser');
const session = require('express-session');
const logger = require('../api/services/loggerService');
const corsMiddleware = require('../api/middlewares/corsMiddleware');
```
express: Das Framework, mit dem der Client-Server erstellt wird.
passport: Authentifizierungs-Middleware für Node.js. Es ermöglicht die Handhabung von Benutzersitzungen und Authentifizierungen.
fs, path: Wird zur Verwaltung von Dateisystemoperationen (fs) und zur Handhabung von Pfaden (path) verwendet.
morgan: Ein HTTP-Request-Logger, der verwendet wird, um Anfragen zu protokollieren.
connect-flash: Ermöglicht Flash-Nachrichten für temporäre Nachrichten, wie z.B. Fehler- oder Erfolgsmeldungen.
cookieParser: Verarbeitet Cookies, die vom Browser gesendet werden.
session: Handhabt die Benutzersitzungen für die Anwendung.
logger: Ein Service zum Protokollieren von wichtigen Nachrichten und Fehlern.
corsMiddleware: Ein Middleware-Service, der Cross-Origin Resource Sharing (CORS) behandelt.


**2. Client-Setup und Middleware**

_Initialisierung des Client-Servers_
```javascript
const client = express();
client.set('trust proxy', 1);
```
Der Express-Client wird initialisiert.
trust proxy: Aktiviert das Vertrauen in den Proxy, was notwendig ist, wenn der Client hinter einem Proxy oder Load Balancer läuft.

_Standard-Middleware_
```javascript
client.use(express.urlencoded({ extended: true }));
client.use(express.json());
client.use(cookieParser());
```
express.urlencoded und express.json: Diese Middleware-Funktionen erlauben es der Anwendung, URL-kodierte und JSON-Daten zu verarbeiten.
cookieParser: Ermöglicht das Verarbeiten von Cookies, um Sitzungen und Benutzerinformationen zu speichern.

_Sitzungsverwaltung und Authentifizierung_
```javascript
client.use(session({
  secret: process.env.SESSION_SECRET,
  resave: true,
  saveUninitialized: false,
  cookie: { secure: process.env.NODE_ENV === 'production' }
}));
client.use(passport.initialize());
client.use(passport.session());
client.use(flash());
```
session: Verwaltet die Benutzersitzungen, indem Cookies verwendet werden. Sitzungsdaten werden nur gespeichert, wenn der Client in einer Produktionsumgebung läuft.
passport: Initialisiert Passport zur Authentifizierung und verwaltet Sitzungen.
flash: Ermöglicht temporäre Nachrichten, wie z.B. Fehler- oder Erfolgsmeldungen, zwischen Seitenaufrufen anzuzeigen.

_CORS-Middleware_
```javascript
client.use(corsMiddleware);
```
Ermöglicht Cross-Origin-Anfragen und stellt sicher, dass der Client auf Ressourcen von anderen Domains zugreifen kann.


**3. Logging**

_Morgan zur Protokollierung von HTTP-Anfragen_
```javascript
morgan.token('remote-addr', (req) => req.headers['x-forwarded-for'] || req.connection.remoteAddress);
morgan.token('url', (req) => req.originalUrl);
const logFormat = '[CLIENT] :remote-addr - :method :url :status :response-time ms - :res[content-length]';
client.use(morgan(logFormat, { stream: { write: (message) => logger.info(message.trim()) } }));
```
Morgan wird verwendet, um HTTP-Anfragen zu protokollieren. Zwei benutzerdefinierte Tokens werden erstellt, um die IP-Adresse des Clients (remote-addr) und die angeforderte URL (url) zu erfassen.
logFormat: Definiert das Format der Protokolleinträge. Anfragen und deren Status werden detailliert mit Zeit und Größe der Antwort protokolliert.


**4. EJS und Statische Dateien**

_EJS als View Engine_
```javascript
client.set('view engine', 'ejs');
client.set('views', path.join(__dirname, '../views'));
client.use(express.static(path.join(__dirname, '../public')));
```
view engine: EJS wird als Template-Engine festgelegt, um dynamische HTML-Dateien zu rendern.
views: Der Pfad zu den EJS-Views wird gesetzt.
express.static: Definiert den Pfad zu statischen Dateien wie CSS, JavaScript und Bildern.


**5. Routen**

_Route-Handler_
```javascript
const indexRoutes = require('./routes/indexRoutes');
const legalRoutes = require('./routes/legalRoutes');
const userProfileRoutes = require('./routes/userprofileRoutes');
const dashRoutes = require('./routes/dashboardRoutes');
const maintenanceRoutes = require('./routes/maintenanceRoutes');
```
Importiert die verschiedenen Routen-Module. Diese Routen regeln, wie der Client auf HTTP-Anfragen reagiert und welche Seiten oder Daten zurückgegeben werden.

_Routen verwenden_
```javascript
client.use('/', indexRoutes);
client.use('/legal', legalRoutes);
client.use('/user', userProfileRoutes);
client.use('/dashboard', dashRoutes);
client.use('/', maintenanceRoutes);
```
Die Routen werden dem Express-Server hinzugefügt. Jede Route wird zu einem bestimmten Pfad gemappt (z.B. /user für Benutzerprofile, /dashboard für Dashboards).


**6. Benutzerbezogene Daten und Fehlerbehandlung**

Benutzerobjekt in res.locals verfügbar machen
```javascript
client.use((req, res, next) => {
  res.locals.user = req.user || null;
  next();
});
```
Setzt den aktuell authentifizierten Benutzer in res.locals.user, sodass er in den EJS-Templates zugänglich ist.

_404-Fehlerbehandlung_
```javascript
client.use((req, res, next) => {
  const err = new Error('Not Found');
  err.status = 404;
  next(err);
});
```
Wenn eine Route nicht gefunden wird, wird ein 404-Fehler generiert und zur Fehlerbehandlung weitergeleitet.

_Allgemeine Fehlerbehandlung_
```javascript
client.use((err, req, res, next) => {
  const currentUser = req.user;
  const statusCode = err.status || 500;
  res.status(statusCode);
  logger.error(`[CLIENT] Error ${statusCode}: ${err.message}`, { stack: err.stack });

  if (req.xhr || req.headers.accept.includes('application/json')) {
    res.status(statusCode).json({
      error: {
        title: statusCode === 401 ? 'Unauthorized' : statusCode === 404 ? 'Not Found' : 'Error',
        message: err.message,
        status: statusCode,
        stack: client.get('env') === 'development' ? err.stack : null,
      },
      currentUser,
    });
  } else {
    res.status(statusCode).render('index/error', {
      isAuthenticated: res.locals.isAuthenticated,
      logoImage: '/assets/img/logo.png',
      logo404: '/assets/img/404.png',
      errortitle: statusCode === 401 ? 'Unauthorized' : statusCode === 404 ? 'Not Found' : 'Error',
      errormessage: err.message,
      errorstatus: statusCode,
      errorstack: client.get('env') === 'development' ? err.stack : null,
      currentUser,
    });
  }
});
```
Die allgemeine Fehlerbehandlung wird verwendet, um Fehler sowohl im JSON-Format (bei API-Anfragen) als auch als HTML-Seiten zu rendern.
Ein spezifisches Template wird für Fehlerseiten verwendet (index/error.ejs).


**7. Client starten**

_Server-Startlogik_
```javascript
const startClient = () => {
  const https = process.env.CLIENT_HTTPS || 'http';
  const port = process.env.CLIENT_PORT || '4000';
  const baseURL = process.env.CLIENT_BASE_URL || 'localhost';

  if (process.env.NODE_ENV === 'production') {
    client.listen(port, () => {
      logger.info(`[CLIENT] Frontend is running on ${https}://${baseURL}:${port}`);
    });
  } else if (process.env.NODE_ENV === 'development') {
    client.listen(port, () => {
      logger.info(`[CLIENT] Frontend is running on ${https}://${baseURL}:${port}`);
    });
  }
};
```
startClient: Diese Funktion startet den Express-Server, der als Frontend-Client fungiert.
https: Die URL-Schema für den Server, basierend auf der Umgebungsvariable CLIENT_HTTPS. Wenn nicht gesetzt, wird der Standardwert 'http' verwendet.
port: Der Port, auf dem der Server lauscht. Er wird aus der Umgebungsvariable CLIENT_PORT gelesen oder verwendet den Standardwert '4000', wenn nicht vorhanden.
baseURL: Die Basis-URL für den Server, die aus der Umgebungsvariable CLIENT_BASE_URL gelesen wird, mit einem Standardwert von 'localhost'.
Start des Servers in Produktions- und Entwicklungsumgebungen
Produktion: Wenn die Umgebungsvariable NODE_ENV auf 'production' gesetzt ist, startet der Server und bindet sich an den definierten Port.
Entwicklung: Bei Entwicklungsumgebungen (d.h. wenn NODE_ENV auf 'development' gesetzt ist) verhält sich der Startprozess identisch.
Sobald der Server erfolgreich gestartet ist, wird eine Nachricht mit den Server-Details geloggt, die angibt, dass das Frontend auf der angegebenen URL läuft.