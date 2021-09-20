Welcome to the Magic-Token wiki!


### Helpful links:
- [Full List of Tokens per Set (@Sryfall)](https://scryfall.com/sets?type=token)
- [Full List of Tokens (@MTG Wiki)](https://mtg.gamepedia.com/Token/Full_List)
- [Custom Tokens & Token Collection Thread (@MTG Salvation)](http://www.mtgsalvation.com/forums/community-forums/creativity/artwork/340749-official-custom-tokens-token-collection-thread)
- [Comprehensive Resource about MtG Tokens (@MTG.onl)](https://www.mtg.onl/)
- [Wizards Article Archive (Search for "Tokens of")](https://magic.wizards.com/en/articles/archive/)


### Documentation:
*(First draft, complete file structure not covered yet)*

- The `<reverse-related>` key connects a card to a certain token. <kbd>Main Case</kbd><br />
**It lists a card or token, which the parent token can be created from - his source.**<br /><br />
That way Cockatrice can pick the information up and displays the correct token in the right click menu of a card and will create a single copy of that token when clicked. This information is placed at the end of the token data and contains card names that create that particular token, as well as information about the created quantity.<br />
This is the most used case as it allows to link the external cards/token creators to the in this file described token details:<br />
`Token <---(reverse-related)--- Card`

    ```xml
    <!-- right clicking the named card will allow you to create the parent token: "Goblin" -->
    <reverse-related>Goblin Instigator</reverse-related>
    ```

    - You can adjust the quantity of tokens that are created to match the cards need:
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
    - Exclude certain token relations from the create `All tokens` option
        ```xml
        <!-- "exclude" defined / the all token option will only create 2 tokens, not 2+4 -->
        <reverse-related count="2">Grizzly Fate</reverse-related>
        <reverse-related count="4" exclude="exclude">Grizzly Fate</reverse-related>
        ```
        In contrast, the option will create 3 different tokens at once for [Bestial Menace](https://scryfall.com/card/mm2/141/bestial-menace), [Trostani's Summoner](https://scryfall.com/card/dgm/110/trostanis-summoner) or e.g. [Somberwald Beastmaster](https://scryfall.com/card/mic/30/somberwald-beastmaster) as none of their `<reverse-related>` entries are marked for exclusion.

- The `<related>` key connects a token to a certain token.<br />
**It lists a token, the parent token can create - his output.**<br /><br />
This is mostly used for edge cases where a token (e.g. an Emblem) creates another token:<br />
`Token ---(related)---> Token`

    ```xml
    <!-- right clicking the parent token will allow you to create the named token: "Kraken" -->
    <related>Kraken</related>
    ```
    <sub>(This is not yet uniformly handled and sometimes reverse-related is still used, or both are used)</sub>