###General
A **combo** is a normally powerful physical attack (or otherwise powerful move) that occurs when a certain sequence of [[moves|Move] is executed. Most weapons have their own combo, and each combo can take from 3-5 moves to execute. The last move of the sequence is replaced by the combo. Bows and some other weapons do not have combos.

###Under the hood
Each weapon has a combo parameter which either contains a 0 (indicating that the weapon has no associated combo) or an array including the prerequisite moves. If the same moves are executed by different weapons (through dual-wielding), the combo will still be executed; the moves must be named and defined separately in order to not trigger the combo.

###Planned features
Soon there will be combos specific to dual-wielding learned through tutors scattered throughout the game. These combos will be specific to the type of weapon (sword, axe), not individual weaponry, and will involve using moves with both weapons in conjunction.