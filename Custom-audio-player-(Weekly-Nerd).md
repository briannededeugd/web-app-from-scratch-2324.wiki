One of the little extras that I really wanted to add was a 'soundtrack', or a little music player. It would play my favorite song and I refer to it as the 'soundtrack' as a little nod to the 8bit videogames I'm referencing throughout the styling of the site.

Since I wanted the player to be as interactive as possible, I really wanted to enable the user to skip forwards and backwards in the song they're playing. A quick online search taught me that to achieve this functionality, I could use a slider as the progress bar, in which the so-called time value would be equal to the time elapsed of the song.

I built the HTML first like this:

```html
<div id="audio-player-container" style="display: none">
	<span id="songtitle">wave to earth - seasons</span>
	<div id="player">
		<button id="play-icon">
			<img src="./img/playbutton.png" alt="Play control" />
		</button>
		<span id="current-time" class="time">0:00</span>
		<input type="range" id="seek-slider" max="100" value="0" />
		<span id="duration" class="time">0:00</span>
	</div>
</div>
```

This is a div inside of the information-box that appears (of which the display value changes) if the soundtrack category is at the front and center. As you can see, I've used `<input type="range">` as the slider, right between the current time and the duration.

Next, I styled it with CSS - and I was lucky! On Wednesday, we had the Weekly Nerd with Kilian Valkhof, and one of the things he told us about (that I took excessive notes of, might I add) was the new ability to manipulate/customize inputs like textboxes and ranges with `appearance: none;` and the `thumb`- and `track`selectors! The notes I took on this subject are as follows (Dutch):

*** 
- Custom toggles
    - De browser heeft al een checkbox die het moeilijke werk voor je doet, functionaliteit hoef je niet zelf te bouwen.
    - Checkbox IN label, maakt niet uit waar je klikt.
    - Sommige HTML zijn raar: vorm elementen en afbeeldingen → replaced content
        - RC: houdt ruimte vrij voor een element, is te vervangen. input elementen zijn dus ook niet stijlbaar. Checkbox kan je niet stijlen.
        - `appearance: none:`: “vervang niet wat ik heb toegevoegd, ik ga hem zelf maken”. met appearance none krijg je de input zelf aan de achterkant terug (track), en pseudo-elementen (bv ::after) (thumb).
            - input { accent-color: ;}
            - input::thumb (bolletje)
            - input::track (achtergrond)
        - :checked kan je dan gebruiken om mee te stijlen.
        - mensen helpen als ze geen muisgebruikers zijn;
            - NIET DOEN - input:focus `outline-none` (vroeger)
            - ACCESSIBLE - `input:focus-visible` (geldt enkel als je niet met de muis interactie hebt met het element, spatiebalk ingebouwd in de browser om te togglen.
            - WEL DOEN - `outline-color: transparant` hij is er wel maar hij is er niet totdat gebruiker high-contrast-mode gebruikt.
        - In html <input type=”checkbox” switch /> voor *SAFARI*
***

With this new accquired knowledge, I could use a similar approach to customize my music player.

CSS:

```css
#audio-player-container {
    justify-content: space-between;
    text-align: center;
}

#play-icon,
#play-icon img,
#previous-song,
#previous-song img,
#next-song,
#next-song img {
    height: 30px;
    min-width: 30px;
    padding: 0;
    background-color: transparent;
    border: none;
    cursor: pointer;
}

#player {
    display: flex;
    gap: 1em;
    align-items: center;
    justify-content: center;
    padding-bottom: 2em;
}

input[type="range"] {
    -webkit-appearance: none;
    background-color: transparent;
    height: 10px;
    appearance: none;
    cursor: pointer;
    width: 35cqw;
}

input[type="range"]::-webkit-slider-thumb {
    position: relative;
    -webkit-appearance: none;
    appearance: none;
    box-sizing: content-box;
    border: 2px solid #76273d;
    height: 15px;
    width: 15px;
    border-radius: 50%;
    background: url("./img/playbutton.png");
    cursor: pointer;
    margin: -7px 0 0 0;
}

input[type="range"]::-moz-range-thumb {
    position: relative;
    box-sizing: content-box;
    border: none;
    height: 20px;
    width: 20px;
    border-radius: 50%;
    background: url("../img/sliderthumb.png");
    background-size: cover;
    cursor: pointer;
    margin: -7px 0 0 0;
}


input[type="range"]::-webkit-slider-runnable-track {
  height: 5px;
  background: url("../img/slider.jpeg");
  border-radius: 16px;
}
``` 

I also used another thing Kilian spoke about: container queries! I've used it to make sure the range always takes up a certain amount of space of the container, which changes based on the screen size.

There was just one issue I ran into; 

[Step eight: Styling the level-category](https://github.com/briannededeugd/web-app-from-scratch-2324/wiki/Styling-the-level-category)