## Main class:
``Card()`` - The main class for generating character and profile cards. 

### Argument:
* ``lang`` - The language in which the data will be acquired. | Type: ``str`` | [Languages Supported](http://github.com)
* ``character_art`` - Transfer artwork to be displayed on cards. | Type: ``dict`` | [Example](http://github.com)
* ``character_id`` - List of character ids to be obtained | Type: ``str`` | [Example](http://github.com)
* ``seeleland`` - Add information from the Seeleland website | Type: ``bool``
* ``user_font`` - Set Custom Font | Type: ``str`` | [Example](http://github.com)
* ``save`` - Save Generated Cards | Type: ``bool`` | **Doesn't work for animated ones**
* ``asset_save`` - Save Assets to Device | Type: ``bool``
* ``remove_logo`` - Remove GitHub logo from cards | Type: ``bool``
* ``cashe`` - Set Cache Settings | Type: ``dict`` | [Example](http://github.com)