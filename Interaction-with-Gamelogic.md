# TLDR
Needed functions ("" - implies currently implemented name in Gamelogic)
|Object|Functions|Objects|
|---|---|---|
|"Table"|CreateGamelogic();"SetWinner(string)";"ResolveSlot(int, string)";"ClearSlots()"|Scripts:"TablePlayer";"SlotsPlayer";"SlotsEnemy"
|Player at Table(?)|"DrawCards(int)";||
|Slot|"GetSlotsPlayer()";"GetSlotsEnemy()";"TurnCards()"; "GetCard()";"GetPosition()";||
|Card|||

# Creation
1. Table creates Gamelogic object and initilases with **init(Table)**.
2. Gamelogic calls **DrawCard(int)** for each player on gamestart and starts the turn.

# Loop
1. **TurnStart()** calls **DrawCard()** for each player.
2. -> waits until **ResolveTurn()** is called
3. The Slots are extracted by differentiating with **GetSlotsPlayer()** and **GetSlotsEnemy()**
4. **ResolveTurn()** first turns the cards with **TurnCards()** checks correspoinding slots by **GetPosition()** and sends their cards for evaluation to **EvaluateCards(Card, Card)** with their played Cards gotten from the slots by calling **GetCard()**.
5. **EvaluateCards()** compares the played Cards and deducts Lifepoints accordingly.
6. Depending on which slot won **EvaluateSlots(int, string)** gets called with the _position and winner_ as parameters. This simply plays the winning animation depending on winner.
7. After resolving all of the **ClearSlots()** empties the slots.
8. At last lifepoints will be checked and either loop to start or **GameEnd(string)**.

# End
If after resolution **GameEnd(string)** is called the Winner either _string "enemy" or "user"_ is given to table via **SetWinner(string)**.