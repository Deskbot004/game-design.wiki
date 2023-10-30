# TLDR
Needed functions ("" - implies currently implemented name in Gamelogic)
|Object|Functions|
|---|---|
|"Table"| ~~CreateGamelogic()~~ -> (*) ;"SetWinner(string)";"ResolveSlot(int, string)";"ClearSlots()"; ~~"GetSlotsPlayer()"~~ -> table.player.slots; ~~"GetSlotsEnemy()"~~ -> table.enemy.slots;|
|Player at Table(?)|"DrawCards(int)";|
|"Slot"|"TurnCards()"; "GetCards()"; ~~"GetPosition()"~~ -> slot.slotPosition;|
|Card|"GetSymbol()"; "GetFunctionsBR()"; "GetFunctionsAR()";"isBasic()";|

(*) I think Gamelogic should be in the scene from the start, so that we can mess with its Attributes from the Editor

# Creation
1. Table creates Gamelogic object and initilases with **init(Table)**.
2. Gamelogic calls **DrawCard(int)** for each player on gamestart and starts the turn.

# Loop
1. **TurnStart()** calls **DrawCard()** for each player.
2. -> waits until **ResolveTurn()** is called
3. The Slots are extracted by differentiating with **GetSlotsPlayer()** and **GetSlotsEnemy()**
4. **ResolveTurn()** first turns the cards with **TurnCards()** checks correspoinding slots by **GetPosition()** and sends their cards for evaluation to **EvaluateCards(Card, Card)** with their played Cards gotten from the slots by calling **GetCards()**.
5. **EvaluateCards()** compares the played Cards and deducts Lifepoints accordingly.
6. Depending on which slot won **EvaluateSlots(int, string)** gets called with the _position and winner_ as parameters. This simply should play the winning animation depending on winner.
7. After resolving all of the **ClearSlots()** empties the slots.
8. At last lifepoints will be checked and either loop to start or **GameEnd(string)**.

# End
If after resolution **GameEnd(string)** is called the Winner either _string "enemy" or "user"_ is given to table via **SetWinner(string)**.

# Cards
I expect a **GetSymbol()** function, returning a String (WIP) containing the Symbol information and a **GetFunctions()** which returns _**TODO idk how this can be saved maybe dictionary**_ containing the funtion and its intensity differentiating between before Res and after Res.

Additionally **GetCards()** called from slot should return a **CardArray()** with the "Normal" Card played on slot 0?

Symbols get interpreted as "scissors","stone","paper","lizard","spock"!