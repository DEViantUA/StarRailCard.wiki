## API Usage Documentation:


> [!NOTE]
> The API is currently free and I do not promise its stable operation.<br>If you want to support API development, go here: **https://www.patreon.com/deviantapi**

### Main path:
```
https://honkaistarrailbot.herokuapp.com/api/{method}
```
### Method:
1. ``card`` - generate character cards.
```
https://honkaistarrailbot.herokuapp.com/api/card
```
2. ``profile`` - get profile and profile card
```
https://honkaistarrailbot.herokuapp.com/api/profile
```

### Params:

1. **Method** ``card``:
    * ``uid`` - UID of the player in the game.
    * ``lang`` - Language in which to generate cards.
    * ``template`` - Card design, only **2**,**3** and **4** available.
    * ``hide`` - Hide UID True/False.
    * ``id`` - characters id, as a string, separated by commas
    * ``image`` - Dictionary with custom images, where the key is the character ID, and the value is a link to the image.

2. **Method** ``profile``:
    * ``uid`` - UID of the player in the game.
    * ``lang`` - Language in which to generate cards.
***
### Examples:

<details>
<summary>Python Requests</summary>

``` python
import requests

def main():
    url = "https://honkaistarrailbot.herokuapp.com/api/card"
    headers = {'Content-Type': 'application/json'}

    data = {
        "uid": "You_UID",
        "lang": "ua",
        "name": "1208, 1205, 1112",
        "image": {"1302": "https://i.pximg.net/img-master/img/2023/06/20/16/53/28/109183352_p0_master1200.jpg"}
    }

    response = requests.post(url, json=data, headers=headers)

    if response.status_code == 200:
        data = response.json()
        if data.get("message") is None:
            print("Request successful")
            print(data)
        else:
            print("Request failed")
            print(data.get("message"))
    else:
        print(f"Request failed with status code {response.status_code}")

# Вызываем функцию для выполнения запроса
main()

```
</details>

<details>
<summary>Python AioHttp</summary>

``` python
import aiohttp
import asyncio

async def main():
    url = "https://honkaistarrailbot.herokuapp.com/api/card"
    headers = {'Content-Type': 'application/json'}

    data = {
        "uid": "You_UID",
        "lang": "ua",
        "name": "1208, 1205, 1112",
        "image": {"1302": "https://i.pximg.net/img-master/img/2023/06/20/16/53/28/109183352_p0_master1200.jpg"}
    }

    async with aiohttp.ClientSession() as session:
        async with session.post(url, json=data, headers=headers) as response:
            if response.status == 200:
                data = await response.json()
                if data.get("message") is None:
                    print("Request successful")
                    print(data)
                else:
                    print("Request failed")
                    print(data.get("message"))
            else:
                print(f"Request failed with status code {response.status}")

asyncio.run(main())

```
</details>

<details>
<summary>JavaScript</summary>

``` javascript
const fetch = require('node-fetch');

async function main() {
    const url = "https://honkaistarrailbot.herokuapp.com/api/card";
    const headers = { 'Content-Type': 'application/json' };

    const data = {
        "uid": "You_UID",
        "lang": "ua",
        "name": "1208, 1205, 1112",
        "image": { "1302": "https://i.pximg.net/img-master/img/2023/06/20/16/53/28/109183352_p0_master1200.jpg" }
    };

    try {
        const response = await fetch(url, {
            method: 'POST',
            headers: headers,
            body: JSON.stringify(data)
        });

        if (response.ok) {
            const responseData = await response.json();
            if (!responseData.message) {
                console.log("Request successful");
                console.log(responseData);
            } else {
                console.log("Request failed");
                console.log(responseData.message);
            }
        } else {
            console.log(`Request failed with status code ${response.status}`);
        }
    } catch (error) {
        console.error("Error during request:", error.message);
    }
}

main();


```
</details>

***
> [!TIP]
> 1. The API only supports POST requests.
> 2. You can make up to 30 requests per minute.
> 3. The result is returned in ``json`` format.
> 4. The types of results are exactly the same as for module generation.
> 5. The generated cards are returned in the form of links; they need to be saved as quickly as possible, otherwise the server may delete them over time or when the storage becomes full.
> [!WARNING]
> **All the errors I processed were returned in json format and contain a ``message`` field, you can check for the presence of this key in the server response if its status is ``200``**