# Scratch

This is where random thoughts and notes are quickly captured

**NOTE:** this page will change often and unexpectedly.

------------------------------------------------------

Original Java project - <https://github.com/stuff-and-exercises/barista-matic>

Derived Java project that has 10 Ingredient items for the Baristamatic -- <https://github.com/MattGuzowski/MattGuzowski_Assignment2>

How to install Nebular - <https://akveo.github.io/nebular/docs/guides/install-nebular#manually>

How to use Nebular with a feature module - <https://akveo.github.io/nebular/docs/guides/create-nebular-page#create-nebular-page>

How to use Nebular icons - <https://akveo.github.io/nebular/docs/components/icon/overview#nbiconcomponent>

Code Sample used for the Button Text overlay - <http://blog.dynamicdrive.com/popular-css-button-hover-effects-explained/>

- CodePen sample of the Button Text Overlay - <http://blog.dynamicdrive.com/popular-css-button-hover-effects-explained/>

UI work:

- [x] Loading or Dispensing notification
- [x] Animation swipe down
- [x] Animation pulse for coffee
- [x] Currency pipe with 2 digits for dollar amount
- [x] Improve the drink text so that it's centerd and wraps if longer than space
- [x] Use CSS Grid for the two Nebular cards
- [x] Fix Bug with DrinksMenu presentational component not disabling buttons
- [x] Split the Menus Drink and Inventory screens into separate components

UI Refactor work:

- [ ] Use the CDK to implement proper Image Overlay
- [ ] Use the Sizing Icons attributes for coffee icon - <https://fontawesome.com/how-to-use/on-the-web/styling/sizing-icons>
- [ ] Report "pulse" bug to the contributors of the font-awesome Angular library.
- [ ] Figure out how to do a Swipe Transition and implement
- [ ] Vertically center the horizontal cards when in Desktop viewport

Automated Testing:

- [ ] Should E2E tests using Cypress
- [ ] Should have Unit tests for Barista Machine component
- [ ] Should have Unit tests for back-end logic

DevOps work:

- [x] Should not need to call refresh and getInventory when Restock is handled
- [x] add the npm version package to the Footer information
  - Used this code snippet in my code - <https://github.com/angular/angular-cli/issues/5190#issuecomment-286876167>
  - Here's another method that could be followed -- <https://medium.com/@amcdnl/version-stamping-your-app-with-the-angular-cli-d563284bb94d>
- [x] Travis auto deploy to Netlify
  - Using this documentation - <https://www.laroberto.com/publishing-in-netlify-via-travisci/>
  - Ended up using the Netlify-CLI - <https://cli.netlify.com/commands/deploy> | <https://www.netlify.com/docs/cli/> | <https://gist.github.com/steffencrespo/829d0900f3314acffe462f2e552dd3f6>
- [ ] ng add Prettier integration
- [ ] Travis auto run of automated tests
- [ ] Add a changelog and semantic releases
- [ ] Add Storybook for component documentation
- [ ] Add Compodoc for code documentation
- [ ] add Greenkeeper.io to keep the packages updated.

Clean up work for back-end logic:

- [x] Should not need to call refresh and getInventory when Restock is handled
- [x] Get rid of the console.log statements and debug comments in back-end logic
- [ ] Will need to fix the OOP aspect of the types code, bring in Menu class
- [ ] Implement SOLID on the back end design
