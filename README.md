# Honduras: El Costo de la Vida

**[▶ Play it in your browser](https://mianiela22.github.io/honduras-prospera/)**: no install, works on phones too.

A browser game about the cost of living in rural Honduras. You guide the Rodríguez family (Carlos, María, Sofía, Miguel and Ana) through 4 years, or 16 seasons, choosing each person's work, school and health care as money, health and family needs keep changing.

I made it to turn the numbers behind poverty into choices a player has to make: keep a teenager in school or send them to work, pay for the clinic or try a home remedy, buy books or save for a bicycle.

## How it plays

- **Pick a goal** at the start: education, money, health or happiness.
- **Each season**, choose an action for every family member: jobs from farm labor to teaching, public or private school, vocational or night school, and a home remedy, the community clinic or the hospital when someone is sick.
- **Seasons change the odds.** The year cycles through dry, rainy, hurricane and harvest seasons, with random good and bad events and family conversations that ask you to decide.
- **Spend what you earn** on things that change daily life, like shoes, books, a radio, a bicycle, indoor plumbing, livestock or a computer, and improve the family's living conditions.
- **Earn achievements** such as First Diploma, Storm Survivor and Moving Up. After 16 seasons, the ending depends on the family's money, health, education, happiness and diplomas.

## Play it

Download the repository and open `index.html` in a browser. There is no build step and nothing to install.

## Code

Plain HTML, CSS and JavaScript, split into modules after the game outgrew a single 3,174-line file:

| File | What it holds |
|---|---|
| `index.html` | Page structure; loads the CSS and scripts |
| `css/styles.css` | Layout, styling and animations |
| `js/data.js` | Game state, family members, jobs, schools, health care, shop items and achievements |
| `js/events.js` | Random events and family conversations |
| `js/ui.js` | Rendering the family, actions and tabs |
| `js/game.js` | Season flow, goals and endings |
| `js/helpers.js` | Shared utilities |

[QUICK_REFERENCE.md](QUICK_REFERENCE.md) explains where to change each part of the game.

## Author

Mirla Irías Carbajal, from La Ceiba, Honduras · [Portfolio](https://mianiela22.github.io/mirla-s-portafolio/) · [LinkedIn](https://www.linkedin.com/in/mirla-irias-carbajal-917168295/)
