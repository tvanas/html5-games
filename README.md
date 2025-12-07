# HTML5 games

Small collection of HTML5 games I created around 2010, when I had my first iPhone 3GS and HTML5 canvas was still new.  
All games run entirely client-side in the browser and support both desktop and mobile. Most of them also persist a local high score.

You can play them live at [pretopia.net](https://pretopia.net).

## Games

| Game                                          | Year | Genre                        | Source code            |
|-----------------------------------------------|------|------------------------------|------------------------|
| **[BrickIt](https://pretopia.net/brickit)**   | 2010 | Arkanoid-style brick breaker | [brickit/](brickit/)   |
| **[BounceIt](https://pretopia.net/bounceit)** | 2011 | Endless vertical jumper      | [bounceit/](bounceit/) |
| **[FloodIt](https://pretopia.net/floodit)**   | 2010 | Color flood puzzle           | [floodit/](floodit/)   |
| **[SweepIt](https://pretopia.net/sweepit)**   | 2010 | Minesweeper                  | [sweepit/](sweepit/)   |
| **[SnakeIt](https://pretopia.net/snakeit)**   | 2017 | Snake                        | [snakeit/](snakeit/)   |

## Technical notes

- Pure HTML5 `<canvas>` and vanilla pre-ES5 JavaScript, no frameworks or build step
- Originally written using `setInterval` and manual FPS tuning, later updated to `requestAnimationFrame`
- Designed for both desktop and early smartphone browsers (iOS 3-4, Android 1.x-2.x)
- Touch controls on mobile, plus keyboard and mouse support on desktop where it made sense
- Local high score saving via `localStorage`
- Effectively "pre-PWA":
  - Installable to the home screen on mobile (before Web App Manifests were standard)
  - Originally supported offline play via AppCache in 2010 (now deprecated and removed from the HTML)

## Screenshots

#### BrickIt
 
[<img src="brickit/screenshots/brickit-iphone3gs-gameplay.png" alt="BrickIt screenshot" />](https://pretopia.net/brickit)

#### BounceIt

[<img src="bounceit/screenshots/bounceit-iphone3gs-gameplay.png" alt="BounceIt screenshot" width="320" />](https://pretopia.net/bounceit)

#### FloodIt

[<img src="floodit/screenshots/floodit-2014-mobile-gameplay.jpg" alt="FloodIt screenshot" width="320" />](https://pretopia.net/floodit)

#### SweepIt

[<img src="sweepit/screenshots/sweepit-2014-mobile-gameplay.jpg" alt="SweepIt screenshot" width="320" />](https://pretopia.net/sweepit)

#### SnakeIt

[<img src="snakeit/screenshots/snakeit-gameplay.jpg" alt="SnakeIt screenshot" width="320" />](https://pretopia.net/snakeit)
