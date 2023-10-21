# TLDR
Needed functions ("" - implies currently implemented name in Gamelogic)
|Object|Functions|Objects|
|---|---|---|
|"Table"|CreateGamelogic();"SetWinner(string)";|Scripts:"TablePlayer";"SlotsPlayer";"SlotsEnemy"
|Player at Table(?)|"DrawCards(int)";||
|Slot|"GetCard()";"GetPosition()";"ResolveSlot(string)"||
|Card|||

# Creation
Table creates Gamelogic object and initilases with **init(Table)**.
Gamelogic calls **DrawCard(int)** for each player on gamestart and starts the turn.

# Loop
**TurnStart()** calls **DrawCard()** for each player.
-> waits until **ResolveTurn()** is called

At last lifepoints will be checked and either loop to start or **GameEnd(string)**.

# End
If after resolution **GameEnd(string)** is called the Winner either _string "enemy" or "user"_ is given to table via **SetWinner(string)**.