Diese Datei ist die Hauptsteuerdatei eines Discord-Bots. Sie importiert verschiedene Module, konfiguriert den Bot-Client, behandelt Befehle und Ereignisse, implementiert spezifische Features (wie den AFK-Status, Autoresponder, Anti-Link-System), und bietet Funktionen, um Informationen über Bots, Mitglieder und Server an den Frontend-Client zu senden.

**1. Import von Discord.js und Modulen**
Der Code beginnt mit der Einbindung der notwendigen Bibliotheken und Discord.js-Komponenten:

```javascript
const {
  Client,
  GatewayIntentBits,
  EmbedBuilder,
  PermissionsBitField,
  Collection,
  Events,
} = require('discord.js');
const fs = require('fs');
```
Client: Das zentrale Objekt für den Bot. Es wird mit verschiedenen Intents erstellt, die festlegen, welche Ereignisse der Bot empfangen kann.
GatewayIntentBits: Ermöglicht dem Bot den Zugriff auf bestimmte Events, wie z.B. Guilds, GuildMessages, etc.
fs: Zum Lesen von Dateisystemen, hier verwendet für das Laden von Dateien.

**2. Erstellen des Discord-Bot-Clients**
```javascript
const client = new Client({
  intents: [
    GatewayIntentBits.Guilds,
    GatewayIntentBits.GuildMessages,
    GatewayIntentBits.MessageContent,
    GatewayIntentBits.GuildMembers,
  ],
});
```
Der Bot wird mit spezifischen Intents initialisiert, die dem Bot Zugriff auf Nachrichten, Inhalte und Mitgliederinformationen ermöglichen.

**3. Sammlung von Befehlen und Präfixen**
```javascript
client.commands = new Collection();
client.prefix = new Map();
```
commands: Speichert alle Befehle, die der Bot ausführen kann.
prefix: Speichert alle benutzerdefinierten Präfix-Befehle.

**4. Laden von Konfigurationsdateien und Logger**
```javascript
require('dotenv').config();
const botConfig = require('../config/botConfig');
const logger = require('../api/services/loggerService');
```
dotenv: Lädt Umgebungsvariablen aus einer .env-Datei.
botConfig: Enthält Konfigurationsdaten des Bots, wie z.B. den Token.
logger: Ein Logging-Service, der für das Protokollieren von Ereignissen und Fehlern zuständig ist.

**5. Funktionen und Event-Handler laden**
```javascript
const functions = fs.readdirSync('./src/bot/functions').filter((file) => file.endsWith('.js'));
const eventFiles = fs.readdirSync('./src/bot/events').filter((file) => file.endsWith('.js'));
const commandFolders = fs.readdirSync('./src/bot/commands');
```
functions: Lädt alle Funktionsdateien des Bots.
eventFiles: Lädt alle Event-Handler für Discord-Ereignisse.
commandFolders: Lädt alle Befehlsdateien.

**6. Präfix-Befehle laden**
```javascript
const prefixFolders = fs.readdirSync('./src/bot/prefix').filter((f) => f.endsWith('.js'));
for (arx of prefixFolders) {
  const Cmd = require('./prefix/' + arx);
  client.prefix.set(Cmd.name, Cmd);
}
```
Hier werden alle benutzerdefinierten Präfix-Befehle geladen und in die client.prefix-Sammlung hinzugefügt.

**7. Starten des Bots**
```javascript
const startBot = () => {
  (async () => {
    for (file of functions) {
      require(`./functions/${file}`)(client);
    }
    client.handleEvents(eventFiles, './src/bot/events');
    client.handleCommands(commandFolders, './src/bot/commands');
    await client.login(botConfig.token);
    client.token = botConfig.token;
  })();
};
```
startBot: Diese Funktion startet den Bot. Sie lädt alle Funktionen, Events und Befehle und meldet den Bot mithilfe des botConfig.token bei Discord an.

**8. Präfix-Befehle Handler**
```javascript
client.on('messageCreate', async (message) => {
  const prefix = process.env.DISCORD_BOT_PREFIX;
  if (!message.content.startsWith(prefix) || message.author.bot) return;
  const args = message.content.slice(prefix.length).trim().split(/ +/);
  const command = args.shift().toLowerCase();
  const prefixcmd = client.prefix.get(command);
  if (prefixcmd) {
    prefixcmd.run(client, message, args);
  }
});
```
Dieser Code überprüft eingehende Nachrichten und führt, wenn das benutzerdefinierte Präfix verwendet wird, den entsprechenden Präfix-Befehl aus.


**9. Informationen für das Frontend abrufen**

_Bots abrufen:_
```javascript
const getBots = async () => {
  let botData = [];
  try {
    // Durchlaufe alle Guilds und deren Mitglieder
    for (const guild of client.guilds.cache.values()) {
      const members = await guild.members.fetch();
      for (const member of members.values()) {
        if (member.user.bot) {
          // Bot-Daten werden gesammelt
          botData.push({...});
        }
      }
    }
  } catch (error) {
    logger.error('[BOT] Error fetching bots:', error);
  }
  return { botData };
};
```

_Mitglieder abrufen:_
```javascript
const getMembers = async () => {
  let memberData = [];
  try {
    for (const guild of client.guilds.cache.values()) {
      const members = await guild.members.fetch();
      members.forEach((member) => {
        memberData.push({...});
      });
    }
  } catch (error) {
    logger.error('[BOT] Error fetching members:', error);
  }
  return { memberData };
};
```

_Server abrufen:_
```javascript
const getServers = async () => {
  let serverData = [];
  try {
    for (const guild of client.guilds.cache.values()) {
      serverData.push({...});
    }
  } catch (error) {
    logger.error('[BOT] Error fetching servers:', error);
  }
  return serverData;
};
```

**10. Join Role System**
```javascript
const joinrole = require('../models/joinroleModel');
client.on(Events.GuildMemberAdd, async (member) => {
  const role = await joinrole.findOne({ Guild: member.guild.id });
  if (!role) return;
  const giverole = member.guild.roles.cache.get(role.RoleID);
  member.roles.add(giverole);
});
```
Beim Hinzufügen eines neuen Mitglieds zu einer Gilde wird diesem automatisch eine Rolle zugewiesen, wenn eine Join-Rollenregel konfiguriert ist.

**11. Anti-Link-System**
```javascript
const linkSchema = require('../models/antilinkModel');
client.on(Events.MessageCreate, async (message) => {
  if (message.content.includes('discord.gg')) {
    const Data = await linkSchema.findOne({ Guild: message.guild.id });
    if (!Data) return;
    message.delete();
  }
});
```
Das Anti-Link-System löscht Nachrichten, die bestimmte Links enthalten, sofern dies konfiguriert ist.

**12. AFK-System**
```javascript
const afkSchema = require('../models/afkModel');
client.on(Events.MessageCreate, async message => {
  const check = await afkSchema.findOne({ Guild: message.guild.id, User: message.author.id });
  if(check) {
    await afkSchema.deleteMany({ Guild: message.guild.id, User: message.author.id });
    message.reply('Welcome back!');
  }
});
```
Wenn ein Benutzer AFK ist und eine Nachricht sendet, wird der AFK-Status aufgehoben.

**13. Bad Words System**
```javascript
const WordSchema = require('../models/wordModel');
client.on('messageCreate', async (message) => {
  const bannedWords = await WordSchema.find({ guildId: message.guild.id });
  const foundBannedWord = bannedWords.some(wordObj => message.content.includes(wordObj.word.toLowerCase()));
  if(foundBannedWord) {
    message.delete();
    message.author.send('Your message contained a banned word.');
  }
});
```
Das Bad-Word-System überprüft Nachrichten auf unerlaubte Wörter und löscht sie gegebenenfalls.

_Exportierte Module_
```javascript
module.exports = {
  startBot,
  getMembers,
  getServers,
  getBots,
};
```
startBot: Startet den Bot.
getMembers: Ruft die Mitgliederinformationen ab.
getServers: Ruft die Serverinformationen ab.
getBots: Ruft die Botinformationen ab.