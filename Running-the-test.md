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
# Functional Test

Those tests are located on `./test/functional`. Only one file will trigger all test is `./test/index/fun.js`.

To run only the functional test you might do

```
yarn test:func
```
or a unique file eg:
```
 npx jest test/functional/index.func.js
```
More info about functional test, [click here](http://www.verdaccio.org/docs/en/unit-testing.html#using-test-functional)

# Web UI Unit Test

Those tests are located on `test/webui` and we use `enzyme` for component rendering. 

To run only an UI test you might do

```
 npx npx jest test/webui/components/header.spec.js
```

# E2E Test

We use [Google Puppeteer](https://github.com/GoogleChrome/puppeteer) to test whether the UI works correctly with the application. All test remains on `./test/e2e/e2e.spec.js`

```
yarn test:e2e
```


# Debugging Test

For debugging test you might have to do something different based on what exactly you need to test. 


