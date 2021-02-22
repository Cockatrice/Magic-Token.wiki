Welcome to the Magic-Token wiki!


### Helpful links:
- [Full List of Tokens per Set (@Sryfall)](https://scryfall.com/sets?type=token)
- [Full List of Tokens (@MTG Wiki)](https://mtg.gamepedia.com/Token/Full_List)
- [Custom Tokens & Token Collection Thread (@MTG Salvation)](http://www.mtgsalvation.com/forums/community-forums/creativity/artwork/340749-official-custom-tokens-token-collection-thread)


### Documentation:
*(First draft, complete file structure not covered yet)*

- The `<reverse-related>` key connects a card to a certain token.
That way Cockatrice can pick the information up and displays the correct token in the right click menu of a card and will create a single copy of that token when clicked.
However, you can adjust the quantity of tokens that are created to match the cards need:
    ```xml
    <!-- no count / one token will be created -->
    <reverse-related>Goblin Instigator</reverse-related>

    <!-- count "2" / two tokens will be created -->
    <reverse-related count="2">Goblin Marshal</reverse-related>

    <!-- count "x" / dialog box will ask how many -->
    <reverse-related count="x">Goblin Goliath</reverse-related>

    <!-- count "x=2" / dialog box will ask how many, 2 pre set as default -->
    <reverse-related count="x=2">Goblin Gathering</reverse-related>
    ```
