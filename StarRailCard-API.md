## API Usage Documentation:


> [!NOTE]
> The API is currently free and I do not promise its stable operation.<br>If you want to support API development, go here: **https://www.patreon.com/deviantapi**

### Main path:
```
https://honkaistarrailbot.herokuapp.com/api/{method}
```
### Method:
1. ``card`` - generate character cards.
2. ``profile`` - get profile and profile card

### Params:

1. Method ``card``:
    * ``uid`` - UID of the player in the game.
    * ``lang`` - Language in which to generate cards.



***
> [!TIP]
> 1. The API only supports POST requests.
> 2. You can make up to 30 requests per minute.
> 3. The result is returned in ``json`` format.
> 4. The types of results are exactly the same as for module generation.
> 5. The generated cards are returned in the form of links; they need to be saved as quickly as possible, otherwise the server may delete them over time or when the storage becomes full.