# Running the test

We use `jest` to run all test, this document aims to explain how the tests are distributed and debug them whether is necessary.

```
yarn run test
```
> It will run all test (unit, functional, webui and e2e)

# Unit Test

Those tests are located on `./test/unit`

## Unit test folder structure

* File name should follow this pattern `file.spec.js`
* New files should be annotated with `// @flow`
* It should be small as possible
* Only use jest [matchers](https://facebook.github.io/jest/docs/en/using-matchers.html)
* Partials should be hosted on `./test/unit/partials`
* A temp folder to simulate store is hosted on `./test/unit/partials/storage` (anything inside this folder cannot be committed)

To run only the unit test you might do

```
yarn test:unit
```
or a unique file eg:
```
 npx jest test/unit/api.spec.js
```




