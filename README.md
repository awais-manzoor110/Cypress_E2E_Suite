# Cypress E2E Suite

An end-to-end purchase test for the [Swag Labs](https://www.saucedemo.com/) demo store, written in JavaScript with Cypress and the Page Object Model.

The test logs in, adds a product to the cart, checks out, verifies that item price plus tax equals the total, confirms the order and logs out. Results go to a Mochawesome HTML report in `cypress/report`.

## Setup

```sh
git clone https://github.com/awais-manzoor110/Cypress_E2E_Suite.git
cd Cypress_E2E_Suite
npm ci
```

## Run

```sh
npm test               # headless
npm run html-report    # in a visible Chrome window
```
