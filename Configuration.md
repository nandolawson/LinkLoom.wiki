<!-- markdownlint-disable MD041 -->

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

|Key|Explanation|
|-|-|
|url|Link to a website|
|text|Text displayed on LinkLoom|
|icon|Any icon from [Font Awesome](https://fontawesome.com/)|

[Font Awesome](https://fontawesome.com/) is an icon library which includes logos for many big services and companies. There are also many standard icons there.

### meta.json

Pretty easy:

```json
{
    "about": "A small description"
    "favicon": "https://url/to/favicon",
    "language": "english",
    "name": "Your name",
    "picture": "https://url/to/picture",
    "title": "An awesome website title!"
}
```

|Key|Explanation|
|-|-|
|about|A small description about you|
|favicon|The icon displayed in browser tabs|
|language|Language used for the credits|
|name|Your name|
|picture|The image to be displayed on the website|
|title|The title displayed in browser tabs|

All available languages can be found in [`this file`](https://github.com/nandolawson/LinkLoom/blob/main/scripts/meta.js).

## Theming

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

|Key|Explanation|
|-|-|
|accent|Text & highlighted buttons color|
|background|Background color|
|button|Button color|
|wallpapers|Wallpapers / background animations|

Available wallpapers are:

- [brokenglass](#brokenglass)
- [characterdrift](#characterdrift)
- [gradient](#gradient)
- [particledrift](#particledrift)

It is also possible to use multiple wallpapers at once. Example:

```json
    "wallpapers": ["gradient", "particledrift"]
```

### Wallpapers

Each wallpaper has its own configuration, which has the same name but ends with _.json_.

#### brokenglass

```json
{
    "amount": 20,
    "possible_colors": [
      "#ffffff",
      "#f8a5a5",
      "#f8c8d8",
      "#6fcf97",
      "#80e0a7",
      "#48c6ef",
      "#f8a5a5",
      "#f9c7a5",
      "#ffddc1",
      "#80aaff",
      "#ff9a8b",
      "#b4f0a0",
      "#b1e1fc",
      "#ffffff",
      "#d3f8e2",
      "#74a9d8",
      "#e6e6fa",
      "#b8c2cc",
      "#dfffd6",
      "#f0e5d8"
    ],
    "size": 25
}
```

The values in _possibleColors_ are hexadecimal color codes. They are there to determine the colors of the glass. There is no set number of colors that can be used. _amount_ sets the number of particles getting generated. _size sets the size of the glass.

#### characterdrift
```json
{
    "amount": 30,
    "characters": [
        "📎",
        "🖇️",
        "🔗"
    ],
    "possibleColors": [
        "#ffffff",
        "#dfffd6"
    ],
    "size": 2
}
```

_amount_ defines the number of characters that appear on the screen, while _characters_ contains all possible characters (or emojis). There is no fixed number of possible characters. With _possibleColors_ you can choose their color. There is also no fixed number here. Finally, _size_ describes how large the characters should be.

#### gradient

```json
{
    "colors": ["#000000", "#101010"],
    "rotation": "45"
}
```

_colors_ must contain two colors to represent the gradient. _rotation_ is the degree of the gradient.

#### particledrift

```json
{
    "amount": 15,
        "possibleColors": [
        "#181818",
        "#3c3c3c",
        "#606060"
    ]
}
```

All the values (except for _amount_) are hexadecimal color codes. They are there to determine the colors of the particles. There is no set number of colors that can be used. _amount_ sets the number of particles getting generated.
