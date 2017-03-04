# Instruktionen zum Pokemon Spiel

[Original Repository](https://github.com/PhantomBot/custom-modules/tree/master/Twitch%20Pokemon%20System)

# Installation

1. Beende PhantomBot und öffne das PhantomBot Verzeichnis.
2. Erstelle ein Backup deiner ```phantombot.db``` und deiner ```botlogin.txt```.
3. Lade die [pokemonSystem.js](https://github.com/PhantomBot/custom-modules/blob/master/Twitch%20Pokemon%20System/scripts/games/pokemonSystem.js) (rechtsklicke den Link und wähle "Ziel speichern unter...") herunter und speichere sie im Verzeichnis ./scripts/games.
4. Lade die [game-pokemonSystem.js](https://github.com/X00LA/PhantomBot-custom-modules-German-Translation/blob/master/TwitchPokemonSystem/scripts/lang/custom/games/games-pokemonSystem.js) (rechtsklicke den Link und wähle "Ziel speichern unter...") herunter und speichere sie im Verzeichnis ./scripts/lang/german/games.

# Befehle

```
!pokehelp                                  - Zeigt alle verfügbaren Befehle für das Spiel.
!catch                                     - Um mit dem Fangen von Pokemons zu beginnen.    
!release (Name oder ID)                    - Um ein Pokemon in die Freiheit zu entlassen.    
!giftpokemon (BenutzerInnename) (Pokemon)  - Schenke ein Pokemon an eine/n andere/n BenutzerIn.        
!pokedex (Name oder ID)                    - Zeigt Informationen zum angegebenen Pokemon.
!setpokemon (Pokemon)                      - Legt das Pokemon als dein favorisiertes Pokemon fest.
!resetpokemon                              - Entfavorisiert das aktuell favorisierte Pokemon.
!team                                      - Zeigt dein aktuelles Pokemon-Team.
!addteam (Pokemon)                         - Fügt den Team das Pokemon hinzu. (Max. 6 Pokemaon pro Team.)
!battle (BenutzerInnenname) (Pokemon)      - Greift den/die gewählte/n BenutzerIn mit dem ausgewählten Pokemon an.
!battle (BenutzerInnenname)                - Greift den/die gewählte/n BenutzerIn mit einem zufälligen Pokemon aus deinem Team an.
!boss                                      - Greife einen Boss an, oder generiere einen neuen Boss nachdem der vorherige besiegt wurde.
!pokefile                                  - Zeigt Informationen zur Menge an Pokemon in deinem Besitz, deinem Süßigkeitenstand und deiner Gewinnstatistik.
!resetratio                                - Setzt deine Gewinnstatistik zurück.
!candy                                     - Zeigt dir, wieviele Süßigkeiten du noch hast. (Süßigkeiten dienen dazu, deine Pokemons zu heilen und dessen EXP zu erhöhen.
!candy (Pokemon)                           - Gibt dem ausgewählten Pokemon 1 Süßigkeit.
!candy (Menge) (Pokemon)                   - Gibt dem Pokemon die gewählte Menge an Süßigkeiten.
!pokereward (Höhe)                         - Lege die Belohnung für das Fangen eines legendären Pokemon fest. (Standard ist 100)
!fightreward (Höhe)                        - Lege die Belohnung für das Fangen eines Pokemons fest. (Standard ist 50)
!bossreward (Höhe)                         - Lege die Belohnung für das Besiegen eines Boss-Pokemon fest. (Standard ist 1000)

```