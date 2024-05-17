* **Documentation**
* [View cards](https://github.com/DEViantUA/StarRailCard/wiki/View-cards)
* [API](https://github.com/DEViantUA/StarRailCard/wiki/StarRailCard-API)
* [Languages-Supported](https://github.com/DEViantUA/StarRailCard/wiki/Languages-Supported)
* [F.A.Q.](https://github.com/DEViantUA/StarRailCard/wiki/F.A.Q.)
* [PyPi](https://pypi.org/project/starrailcard/)
* [Telegram](https://t.me/enkacardchat)
* [Patreon](https://www.patreon.com/deviantapi)
* [GitHub](https://github.com/DEViantUA/StarRailCard)


## Main class:
``Card()`` - The main class for generating character and profile cards. | [Example](https://github.com/DEViantUA/StarRailCard/blob/main/Examples/Card.py)

### Argument:
* ``lang`` - The language in which the data will be acquired. | Type: ``str`` | [Languages Supported](https://github.com/DEViantUA/StarRailCard/wiki/Languages-Supported)
* ``character_art`` - Transfer artwork to be displayed on cards. | Type: ``dict`` | [Example](https://github.com/DEViantUA/StarRailCard/blob/main/Examples/character_art.py)
* ``character_id`` - List of character ids to be obtained | Type: ``str`` | [Example](https://github.com/DEViantUA/StarRailCard/blob/main/Examples/character_id.py)
* ``seeleland`` - Add information from the Seeleland website | Type: ``bool``
* ``user_font`` - Set Custom Font | Type: ``str`` | [Example](https://github.com/DEViantUA/StarRailCard/blob/main/Examples/user_font.py)
* ``save`` - Save Generated Cards | Type: ``bool`` | **Doesn't work for animated ones**
* ``asset_save`` - Save Assets to Device | Type: ``bool``
* ``boost_speed`` - Loads character assets. | Type: ``bool`` | **Fills up the device memory**
* ``remove_logo`` - Remove GitHub logo from cards | Type: ``bool``
* ``enka``  - Use EnkaNetwork API | Type: ``bool`` | MiHoMo API is used by default.
* ``cashe`` - Set Cache Settings | Type: ``dict`` | [Example](https://github.com/DEViantUA/StarRailCard/blob/main/Examples/cashe.py)
* ``api_data`` - Pass your data received via: api.ApiMiHoMo | Type: ``MiHoMoApi`` | [Example](https://github.com/DEViantUA/StarRailCard/blob/main/Examples/api_data.py)
* ``user_agent`` - Custom User-Agent | Type: ``str``
* ``proxy`` - Proxy as a string | Type: ``str``
* ``color`` - Set a custom color for a character | Type: ``dict`` | [Example](https://github.com/DEViantUA/StarRailCard/blob/main/Examples/color.py)

> [!WARNING]  
> Parameter: ``boost_speed`` can fill your device's memory.

## Functions: create_profile
* ``create_profile()`` - Function for generating a user profile card. | [Example](https://github.com/DEViantUA/StarRailCard/blob/main/Examples/create_profile.py)
### Argument:
* ``uid`` - UID of the user in the game | Type: ``int``
* ``style`` - Card style. | Type: ``int`` | **Defaults: ``1``**
* ``hide_uid`` - Hide UID. | Type: ``bool`` | **Defaults: ``False``**
* ``background`` - Link to custom card background. | Type: ``str`` | [Example](https://github.com/DEViantUA/StarRailCard/blob/main/Examples/creat_profile_background.py)
* ``force_update`` - Forced update of user data. | Type: ``bool`` | **Defaults: ``False``**

## Functions: create
* ``create()`` - Function for generating character cards. | [Example](https://github.com/DEViantUA/StarRailCard/blob/main/Examples/creat.py)
### Argument:
* ``uid`` - UID of the user in the game | Type: ``int``
* ``style`` - Card style. | Type: ``int`` | **Defaults: ``1``**
* ``hide_uid`` - Hide UID. | Type: ``bool`` | **Defaults: ``False``**
* ``force_update`` - Forced update of user data. | Type: ``bool`` | **Defaults: ``False``**

------

> [!NOTE]  
> Subsequent functions must be called before the main functions: ``create()`` and ``create_profile()``

## Functions: set_lang
* ``set_lang()`` - Function for generating character cards. | [Example](https://github.com/DEViantUA/StarRailCard/blob/main/Examples/set_lang.py)
### Argument:
* ``lang`` - The language in which the data will be acquired. | Type: ``str`` | [Languages Supported](https://github.com/DEViantUA/StarRailCard/wiki/Languages-Supported)

## Functions: set_user_font
* ``set_user_font()`` - Will install a custom font. | [Example](https://github.com/DEViantUA/StarRailCard/blob/main/Examples/set_user_font.py)
### Argument:
* ``user_font`` - Font path or font name. | Type: ``str``


## Utils function:
> [!NOTE]
> Additional functions will be provided here to help with development.

## Function: get_link_image
* ``get_link_image()`` - Allows you to save the user's image to the server and access it via a link | [Example](https://github.com/DEViantUA/StarRailCard/blob/main/Examples/get_link_image.py)
### Argument:
* ``img`` - Link to image or image in format: ``base64`` | Type: ``str``
* ``api_key`` - The API key was obtained here: https://api.imgbb.com/ | Defaults: ``None``.

## Function: is_valid_image
* ``is_valid_image()`` - Check the image from the link or not | [Example](https://github.com/DEViantUA/StarRailCard/blob/main/Examples/is_valid_image.py)
### Argument:
* ``url`` - Link to image | Type: ``str``
* ``session`` -  aiohttp or other session. | Type: ``session`` | Defaults: ``None``.
* ``allow_redirects`` - Allow redirection. | Type: ``bool`` | Defaults: ``True``.
> [!IMPORTANT]  
> This function also accepts other parameters related to requests.

