If you need help, you can join [our discord](https://github.com/IDontCodee/Incognito#discord-server).

## Add Games

More games can be added to Incog by editing gs.json in a format:

```json
    {
      "img": "./img/gs/game.jpg",
      "location": "./source/gameloc/",
      "category": "",
      "title": "Game Title"
    },
````

`img` images are only located in `/img/gs/`.

Category should be set for the game you are adding

It can be set to:

* multi
* web
* indie
* n64
* gfn

You can also add

`"featured": true`

to make a entry featured.

Working example:

```json
    {
      "img": "./img/gs/flappybird.jpg",
      "location": "/source/flappybird/",
      "category": "web",
      "title": "Flappy Bird"
    },
```

## Add Themes

This part is coming soon!