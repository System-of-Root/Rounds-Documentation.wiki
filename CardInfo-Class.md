The CardInfo class is used to store basic info about a card.

# Functions: 

## Public: 

### RPCA_ChangeSelected(bool setSelected):void

Changes the card that is selected

//Params: 
* setSelected: Whether the card is becoming selected or deselected

## Private: 

### Awake():void

Instantiates the object used for the card visuals

# Fields: 

## Public: 

* allowMultiple:bool - Whether you can get multiple copies of this card

* blacklistedCategories:CardCategory[] - A list of card categories that are incompatible with this card

* cardArt:GameObject - The art of the card

* cardBase:GameObject - Holds the base visuals and layout of a card 

* cardColor:Color - A partial influence on the background particles of a card

* cardDestription:string - The description of a card

* cardName:string - The name of a card

* cardStats:CardInfoStat[] - The stats on a card

* categories:CardCategory[] - The categories connected to the card, used for blacklisting it with other cards

* colorTheme:CardThemeColor.CardThemeColorType - The theme of the card, adjusting some of its colors

* rarity:Rarity - The rarity of the card

* soundDisableBlockBasic:bool - Disables the sound of blocking

* sourceCard:CardInfo - The card that gets added when selecting the card

* sprite:Sprite - The background image on a card, renders behind the card art

* Rarity:enum - The list of card raritys