### The main class for generating character cards.

***



### Arguments:

* ``lang`` - Argument for setting the language of the cards. | Type: ``str`` | Default: ``en`` | [Supported languages](https://github.com/DEViantUA/StarRailCard#languages-supported)
* ``characterImgs`` - Argument to pass custom character card image | Type: ``dict`` | Default: ``None`` | [More info](https://github.com/DEViantUA/StarRailCard/blob/main/documentation/characterImgs.md)
* ``characterName`` - The argument allows you not to generate all the characters, but only the one you want to receive. | Type: ``str`` | Default: ``None`` | [More info](https://github.com/DEViantUA/StarRailCard/blob/main/documentation/characterName.md)
* ``hide`` - Display or not UID on the card | Type: ``bool`` | Default: ``False`` 
* ``save`` - Save generated cards or not | Type: ``bool`` | Default: ``False`` | [More info](https://github.com/DEViantUA/StarRailCard/blob/main/documentation/save.md)
* ``background`` - The setting for ``template = 2`` creates a card image with a background. | Type: ``bool`` | Default: ``True``
* ``template`` - Select a card template. | Type: ``int`` | Default: ``3`` | [More info](https://github.com/DEViantUA/StarRailCard/blob/main/documentation/template.md)
* ``seeleland`` - Only for some templates, adds statistics from ``seeleland`` website | Type: ``bool`` | Default: ``False``



### Methods:

* [creat](https://github.com/DEViantUA/StarRailCard/blob/main/documentation/creat.md) - Generates character cards.
* [get_profile](https://github.com/DEViantUA/StarRailCard/blob/main/documentation/get_profile.md) - Returns information about users, also can generate a profile card.
* get_relict - Generates character artifact cards.
* add_author - Adds the caption of the author of the original custom images.