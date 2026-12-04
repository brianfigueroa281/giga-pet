# Giga Pet — Groot

A virtual pet game built with HTML, CSS, JavaScript and jQuery. Your pet is Baby Groot: feed him, play with him, exercise him and water him, and he reacts to everything you do.

**Live demo:** https://brianfigueroa281.github.io/giga-pet/
**Source code:** https://github.com/brianfigueroa281/giga-pet

Author: Brian Figueroa

## Files

| File | What it holds |
|---|---|
| `index.html` | Page layout: pet image, speech bubble, stats dashboard, buttons, activity log |
| `script.js` | All game logic (the `pet_info` object, button behaviors, notifications, animations, sound) |
| `style.css` | Styling, plus the dance and "sad" visual states |
| `images/groot.jpg` | Pet image (replaces the starter image) |

## How the requirements are met

| Requirement | Where it is |
|---|---|
| `pet_info` object with `name`, `weight`, `happiness` and starting values | `script.js`, line 26: `{ name: "Groot", weight: 8, happiness: 10, water: 5 }` |
| Treat adds happiness and weight | `clickedTreatButton()` (+2 happiness, +1 lb) |
| Exercise lowers happiness and weight | `clickedExerciseButton()` (−2 happiness, −2 lbs) |
| Play adds happiness and lowers weight | `clickedPlayButton()` (+3 happiness, −1 lb) |
| Stats can't go below zero | `checkWeightAndHappinessBeforeUpdating()` clamps weight, happiness and water at 0 (and water at its max of 10) |
| New action button | **Water** button → `clickedWaterButton()` |
| New behavior tied to the new button | New **Water** stat (0–10), shown under Happiness. Play and Exercise use up water, and Groot refuses to move when he's out (`tooThirsty()`). A **Mood** stat is also shown, based on happiness. |
| Visual notification after each button press (no `console.log()` or `alert()`) | A speech bubble above Groot (`grootSays()`) shows a line like "I am Groot!" with a translation underneath, then fades out. Every action is also added to the on-page **Activity log**. |
| Two jQuery methods not covered in class, with comments | `.dblclick()` and `.appendTo()`, explained below and in comments in `script.js` |
| Replaced the starter image | `images/groot.jpg` |

## The two new jQuery methods

### 1. `.dblclick(handler)` — https://api.jquery.com/dblclick/
Runs a function only when the user double-clicks an element. A single click does nothing.
In this project, double-clicking Groot calls `grootDance()`. He does a dance animation and gains +1 happiness. It works as a hidden "secret" action. The page shows a tip so users know about it.

```js
$('.pet-image').dblclick(grootDance);
```

### 2. `.appendTo(target)` — https://api.jquery.com/appendTo/
Adds the selected or newly created element to the end of the target element. It does the same job as `.append()`, but in the reverse order: `$(item).appendTo(target)` instead of `$(target).append(item)`. That lets you create an element and insert it in a single chain.
In this project, every action creates a new `<li>` with a timestamp and adds it to the activity log:

```js
$('<li>').text(time + " - " + message).appendTo('.log');
```

The log keeps only the last 6 entries.

## Extras (above and beyond)

- **Animations:** Groot bounces after treats and play, and shakes after exercise or when he's thirsty or full (jQuery `.animate()`). He also has a CSS dance animation.
- **Sound effects:** each action plays its own beep, generated with the Web Audio API, so no sound files are needed.
- **Mood system:** happiness sets the mood (Wilting / Meh / Happy / Ecstatic), and Groot turns gray when he's sad.
- **Water mechanic:** a resource you have to manage, which ties the new button into the other actions.
- **Randomized dialogue:** each action picks from several lines, so Groot doesn't repeat himself every time.

## Running it

Open the [live demo](https://brianfigueroa281.github.io/giga-pet/) in Chrome, or download the repo and open `index.html`. jQuery 2.2.1 is loaded from the jQuery CDN.
