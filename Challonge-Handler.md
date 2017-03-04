# Instruktionen für Challonge Handler

[Original Repository](https://github.com/PhantomBot/custom-modules/tree/master/Challonge%20Handler)

# Installation

1. Beende PhantomBot und öffne das PhantomBot Verzeichnis.
2. Erstelle ein Backup deiner ```phantombot.db``` und deiner ```botlogin.txt```.
3. Lade die [challongeHandler.js](https://github.com/PhantomBot/custom-modules/blob/master/Challonge%20Handler/scripts/handlers/challongeHandler.js) (rechtsklicke den Link und wähle "Ziel speichern unter...") herunter und speichere sie im Verzeichnis ./scripts/handlers.
4. Lade die [challongeHandler.js](https://github.com/PhantomBot/custom-modules/blob/master/Challonge%20Handler/scripts/discord/handlers/challongeHandler.js) (rechtsklicke den Link und wähle "Ziel speichern unter...") herunter und speichere sie im Verzeichnis ./scripts/discord/handlers.
5. Lade die [handlers-challongeHandler.js](https://github.com/X00LA/PhantomBot-custom-modules-German-Translation/blob/master/ChallongeHandler/scripts/lang/custom/handlers/handlers-challongeHandler.js) (rechtsklicke den Link und wähle "Ziel speichern unter...") herunter und speichere sie im Verzeichnis ./scripts/lang/custom/handlers.
6. Erstelle auf [challonge.com](https://challonge.com) einen Account oder logge dich dort ein.
7. Generiere [hier](https://challonge.com/settings/developer) einen API Schlüssel und gib ihn mit !challongekey -DEIN API SCHLÜSSEL- an den Bot weiter.

FERTIG

# Befehle

```
!tournament         - Zeogt das letzte Turnier und den aktuelle Stand.
!report             - Zeigt einen Link zum aktuell laufenden Turnier um deine Ergebnisse melden zu können.
!match              - Zeigt das letzte beendete Spiel.
!last               - Zeigt das letzte, beendete Turnier.
!challongekey (API) - Setzt den API-Schlüssel für dein Konto, um Turnierdaten abzurufen.
(Kommt bald) !signup 
```