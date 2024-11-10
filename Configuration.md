There are two files which needs to be configurated: [`links.json`](https://github.com/nandolawson/LinkLoom/blob/main/config/links.json) and [`meta.json`](https://github.com/nandolawson/LinkLoom/blob/main/config/meta.json). These files are in the config folder.

### links.json

Put some URLs and the corresponding information in this format:

```json
[
    {
        "url": "https://example.com/1",
        "text": "Example 1",
        "icon": "Any icon from Font Awesome"
    },
    {
        "url": "https://example.com/2",
        "text": "Example 2",
        "icon": "Any icon from Font Awesome"
    }
]
```

### meta.json

Pretty easy:

```json
{
    "favicon": "https://url/to/favicon",
    "language": "english",
    "name": "Your name",
    "picture": "https://url/to/picture",
    "title": "An awesome website title!"
}
```

All available languages can be found in [`this file`](https://github.com/nandolawson/LinkLoom/blob/main/scripts/meta.js).

## Theme configuration

There is [`theme.json`](https://github.com/nandolawson/LinkLoom/blob/main/config/theme.json), which is located in the config folder, and the wallpaper config files, which are located in a subfolder of the config folder called wallpaper.

### theme.json

This file looks like this:

```json
{
    "accent": "#ffffff",
    "background": "#000000",
    "button": "#333333",
    "wallpapers": ["particledrift"]
}
```

All values (except for wallpaper) should be color codes as hexadecimal values. Here is a explanation for every of them:

- _`accent`_ is for the color of the text and for highlighted buttons
- _`background`_ is the color of the background
- _`button`_ is the color of the buttons
- _`wallpapers`_ sets the animated wallpaper or even multiple at once

Available wallpapers are:
- _`brokenglass`
- _`characterdrift`
- _`gradient`
- _`particledrift`

### particledrift.json

```json
{
    "amount": 15,
    "particle1": "#181818",
    "particle2": "#3c3c3c",
    "particle3": "#606060"
}
```

All the values (except for amount) are hexadecimal color codes. They are there to determine the colors of the particles. amount sets the number of particles getting generated.