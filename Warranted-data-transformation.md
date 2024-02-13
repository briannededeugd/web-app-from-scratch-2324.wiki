The data of the 'Native' category can get pretty complex, because it's an array of objects of which I want the property key as well as the value in my frontend, but I only have one paragraph to fill. My issue was that the data was loading, but it only displayed the last object in the Native array. I fixed this by adding an empty string to accumulate the HTML content, so that each collected object could get added to the frontend, and the different objects got added up, rather than being replaced by each other. <br />

The issue and the code: <br/>
<img width="300" alt="oldnative" src="https://github.com/briannededeugd/web-app-from-scratch-2324/assets/92082302/7614ef13-13f4-40ef-a2da-10ae7e691853">

```js
const category = data[elementKey];
if (Array.isArray(category)) {
	console.log(category, "is an array");
	category.forEach((livingInfo) => {
		for (const [key, value] of Object.entries(livingInfo)) {
			console.log(`${key}: ${value}`);
			infoText.textContent = `${key}: ${value}`;
		}
	});
	infoHeading.textContent = elementKey;
}
```

The fix and its code: </br>

<img width="300" alt="newnative" src="https://github.com/briannededeugd/web-app-from-scratch-2324/assets/92082302/3fda52ea-9bb4-4e0f-9984-0337f8ec02f6">

```js
if (Array.isArray(category)) {
			let fullHtml = ""; // Initialize an empty string to accumulate the HTML content
			category.forEach((livingInfo) => {
				for (const [key, value] of Object.entries(livingInfo)) {
					fullHtml += `${key}: ${value}<br />`; // Append each key-value pair with a line break
				}
			});
			infoText.innerHTML = fullHtml; // Set the innerHTML to include line breaks
		} else {
			infoText.textContent = category;
		}
```

[Step seven: Custom audio player (Weekly Nerd)](https://github.com/briannededeugd/web-app-from-scratch-2324/wiki/Custom-audio-player-(Weekly-Nerd))