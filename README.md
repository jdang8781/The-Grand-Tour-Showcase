# The Grand Tour

An Oregon Trail-inspired game where you take your band on a world tour and learn music history at every stop. Built in Python with pygame for COMP1405 at Carleton University (Fall 2026).

> The source code is in a private repository because it's a course assignment. Feel free to reach out if you'd like to see it.

![Title screen](screenshots/1_splash_screen.png)

## How it plays

1. **Build your band.** Name your party leader and four bandmates, then pick your role: vocalist, percussionist, or one of five instrumentalists. Each role starts with a different budget.
2. **Gear up.** Spend your budget on merch, instruments, costumes, marketing and plane tickets before you head out.
3. **Pick where to debut.** Choose a region, a country and a season. There are 15 countries across North America, Asia, Europe and South America, each with 8 real landmarks.
4. **Choose your route.** Landmarks are linked by roads stored in an adjacency matrix, so every choice changes which places you can reach next and how your tour ends.
5. **Hit the road.** Watch the tour bus drive to the next city. Random events like a bandmate getting sick or running into a celebrity can pop up along the way.
6. **Learn at every stop.** Each landmark comes with a fact about its musical history, from Scott Joplin in St. Louis to the Beatles at the Nippon Budokan.
7. **Play minigames for cash.** Test what you've learned in the Landmark Quiz, or try the Challenge Quiz on your map's routes and distances. Pass to earn money for your band.

## Screenshots

| On the road | Arriving at a landmark |
|---|---|
| ![Travelling](screenshots/2_travelling.png) | ![Arrival](screenshots/3_arrival.png) |

![End of the tour](screenshots/4_ending.png)

## Features

- 120 landmarks across 15 countries, each with a music history fact
- Branching routes using a weighted adjacency matrix
- Two quiz minigames with rewards: landmark trivia that grows as your tour goes on, and randomly generated route questions
- Pause menu during travel: resume, play a quiz or end the game
- Random travel events, with a `--debug` flag that raises their odds for testing
- Animated travel screen with moving clouds and ground

## Built with

- Python 3
- pygame, through the course's base module

## Credits

Made by Jenny Dang. Landmark facts, quiz questions and the arrival artwork were generated with ChatGPT, and parts of the code were written with help from AI tools. Icons from [game-icons.net](https://game-icons.net).
