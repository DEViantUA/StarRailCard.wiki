### Additional functions and capabilities will be described here.


# Q: How to save animation?
> You can use ``save_gif()`` function you can save in 2 ways and 2 formats. | [Example](https://github.com/DEViantUA/StarRailCard/blob/main/Examples/save_gif.py)

* ``Pillow`` method supports formats: ``webp`` and ``gif`` 
* ``Moviepy``: method only supports ``gif``
### Argument:
* ``type`` - ``pillow`` or ``moviepy`` | Type: ``str`` | Default: ``pillow``
* ``format`` - ``gif`` or ``webp`` | Type: ``str`` | Default: `gif`
* ``name_file`` - Name of the saved file. | Type: ``str`` | Default: `None`
* ``resize`` - Reduce card size. | Type: ``tuple`` | Default: `None`