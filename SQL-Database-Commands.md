# Instruktionen zum SQL Database Commands Modul

[Original Repository](https://github.com/PhantomBot/custom-modules/tree/master/SQL%20Database%20Commands)

# Installation

1. Beende PhantomBot und öffne das PhantomBot Verzeichnis.
2. Erstelle ein Backup deiner ```phantombot.db``` und deiner ```botlogin.txt```.
3. Lade die [databaseCommand.js](https://github.com/PhantomBot/custom-modules/blob/master/SQL%20Database%20Commands/scripts/commands/databaseCommand.js) (rechtsklicke den Link und wähle "Ziel speichern unter...") herunter und speichere sie im Verzeichnis ./scripts/commands.
4. Lade die [databaseCommand.js](https://github.com/X00LA/PhantomBot-custom-modules-German-Translation/blob/master/SQLDatabaseCommands/scripts/lang/custom/databaseCommand.js) (rechtsklicke den Link und wähle "Ziel speichern unter...") herunter und speichere sie im Verzeichnis ./scripts/lang/custom/commands.

# Befehle

```
!dbedit clear [Tabelle]                 - Bereinigt die angegebene Tabelle.    
!dbedit remove [Tabelle] [Schlüssel]    - Bereinigt den angegebenen Schlüssel in der angegebenen Tabelle.    
```