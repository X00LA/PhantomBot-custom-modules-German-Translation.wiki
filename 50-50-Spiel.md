# Instruktionen zum 50/50 Spiel

[Original Repository](https://github.com/PhantomBot/custom-modules/tree/master/5050game)

# Installation

1. Beende PhantomBot und öffne das PhantomBot Verzeichnis.
2. Erstelle ein Backup deiner ```phantombot.db``` und deiner ```botlogin.txt```.
3. Lade die [5050game.js](https://github.com/PhantomBot/custom-modules/blob/master/5050game/5050game.js) (rechtsklicke den Link und wähle "Ziel speichern unter...") herunter und speichere sie im Verzeichnis ./scripts/custom.
4. Lade die [custom-5050game.js](https://github.com/X00LA/PhantomBot-custom-modules-German-Translation/blob/master/5050game/scripts/lang/custom/games/custom-5050game.js) (rechtsklicke den Link und wähle "Ziel speichern unter...") herunter und speichere sie im Verzeichnis ./scripts/lang/custom/games.

# Befehle

```
!5050 [Wetteinsatz]       - Plaziert eine Wette    
!5050 setmaxbet [Höhe]    - Maximal erlaubter Wetteinsatz    
!5050 setwinpct [1-1000]  - Legt die Gewinnmarge für die Gewinne der SpielerInnen fest.        
                            50 sind 50%. Wenn ein/e SpielerIn 100 einsetzt, beträgt der Gewinn 50.        
                            100 sind 100%. Wenn ein/e SpielerIn 100 einsetzt, beträgt der Gewinn 100.        
                            500 sind 500%. Wenn ein/e SpielerIn 100 einsetzt, beträgt der Gewinn 500.
```