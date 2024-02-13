Since the information-container has a fixed size and I wanted each category to be just as appealing to look at as the next, I opted to create a fully static progressbar - the exact opposite of what I did with the audio player.

My original plan was to have the progressbar represent which 'level' I'm on, or which age I am, but the issue with that was with the percentage of my progress. Does being 20-years-old mean that I'm 20% into my life? I don't know when I'm going to die, so who's to say? In any case, it felt a bit iffy to make a life-progressbar, so instead, I thought about how my favorite games display your level or age.

In my absolute favorite game, the Sims, a Sim's age is shown by a progressbar as well. This progressbar shows how many days are left until your sim ages up, with their current age (or rather age category, like Teen or Young Adult) at the left of the bar, and the age they're turning at the right.

![afbeelding](https://github.com/briannededeugd/web-app-from-scratch-2324/assets/92082302/acc8d50a-5d26-4ed7-b043-4ea98cbf7d8c)

[Image source](https://answers.ea.com/t5/Bug-Reports/BY-DESIGN-Age-groups-start-with-random-days-added-from-CAS/td-p/7189326)

I decided to use this as an example and build my age-indicator in a similar fashion, starting out with some HTML:

```html
<div id="leveldisplay" style="display: none">
	<span id="prevlevel"></span>
	<div id="levelcontainer">
		<div id="levelindicator"></div>
	</div>
	<span id="nextlevel"></span>
</div>
```

Styling with some CSS:

```css
#leveldisplay {
    justify-content: space-between;
    align-items: center;
    margin-bottom: 2em;
}

#prevlevel,
#nextlevel {
    height: 15px;
    width: 15px;
    padding: .25em;
    color: rgb(42, 49, 59);
    background: url("../img/levelnumberbox.png") ;
    background-size: cover;
    text-align: center;
}

#levelcontainer {
    height: 10px;
    border-radius: 15px;
    background-color: #2c5766;
    width: 50cqw;
}

#levelindicator {
    position: relative;
    height: 10px;
    border-radius: 15px;
    background-color: #1c272b;
    width: 90%;
}

#levelindicator::after {
    content: '';
    display: block;
    background-image: url("../img/avatar.png");
    background-size: cover;
    border-radius: 16px;
    height: 30px;
    width: 30px;
    position: absolute;
    right: -5vw;
    bottom: -1.15vh;
}
```

And dynamically loading in the right data with Javascript:

```js
if (elementKey === "level") {
	levelDisplay.style.display = "flex";
	prevLevel.textContent = category;
	nextLevel.textContent = `${category + 1}`;
	infoText.textContent = `Brianne is very close to level ${category + 1}! Her date of upgrade is February 24th. Keep your eye on her status to catch the upgrade live!`;
} else {
	levelDisplay.style.display = "none";
}
```

And now I have my very own vanilla levelbar!

<img width="300" alt="Screenshot 2024-02-13 at 17 10 41" src="https://github.com/briannededeugd/web-app-from-scratch-2324/assets/92082302/4c27be93-5fd2-42d5-b906-d938ae3c3246">

[Step nine: Incorporating an external API](https://github.com/briannededeugd/web-app-from-scratch-2324/wiki/Incorporating-an-external-API)