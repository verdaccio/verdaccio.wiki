> This notes are not valid for branch `5.x` a.k.a Verdaccio 5, please refer to the README file.

# Running the test

We use `jest` to run all test, this document aims to explain how the tests are distributed and debug them whether is necessary.

> If you have cloned the repository first time, run `yarn run build:webui` first otherwise test will fail

```
yarn run test
```
> It will run all test (unit, functional, webui)

to include `e2e` test you will need to run

```
yarn run test:all
```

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
 npx jest test/unit/api.spec.js --runInBand=true --coverage=false
```
> `--runInBand=true --coverage=false` will help to run faster test and easy to debug

# Functional Test

Those tests are located on `./test/functional`. Only one file will trigger all test is `./test/index/fun.js`.

To run only the functional test you might do

```
yarn test:func
```
or a unique file eg:
```
 npx jest test/functional/index.func.js --runInBand=true --coverage=false
```
More info about functional test, [click here](http://www.verdaccio.org/docs/en/unit-testing.html#using-test-functional)

#### Compile before run a test with `npx jest` 

If you use `yarn run test:func` that handles automatically compiling, but, using `npx jest xxx` [you will need to compile manually](https://github.com/verdaccio/verdaccio/wiki/Build-Source-Code#compile-project) otherwise your changes on app source code won't be visible for your test.

> We don't use `babel-node` test because is not fast enough.

# Web UI Unit Test

Those tests are located on `test/webui` and we use `enzyme` for component rendering. 

To run only an UI test you might do

```
 npx npx jest test/webui/components/header.spec.js --runInBand=true --coverage=false
```

# E2E Test

We use [Google Puppeteer](https://github.com/GoogleChrome/puppeteer) to test whether the UI works correctly with the application. All test remains on `./test/e2e/e2e.spec.js`

```
yarn test:e2e
```

# Debugging Tests

For debugging test you might have to do something different based on what exactly you need to test. 

### Endpoints debug
If you want to debug any endpoint information you might enable the `express` [debug mode](https://expressjs.com/en/guide/debugging.html).

```
➜ DEBUG=express:* npx jest test/unit/api.spec.js 
  express:application set "x-powered-by" to true +0ms
  express:application set "etag" to 'weak' +2ms
  express:application set "etag fn" to [Function: generateETag] +0ms
  express:application set "env" to 'test' +0ms
  express:application set "query parser" to 'extended' +0ms
  express:application set "query parser fn" to [Function: parseExtendedQueryString] +0ms
  express:application set "subdomain offset" to 2 +1ms
  express:application set "trust proxy" to false +0ms
  express:application set "trust proxy fn" to [Function: trustNone] +0ms
  express:application booting in test mode +0ms
  express:application set "view" to [Function: View] +0ms
  express:application set "views" to '/Users/user/projects/verdaccio.git/views' +1ms
  express:application set "jsonp callback name" to 'callback' +0ms
  express:application set "env" to 'test' +0ms
  express:router use '/' query +0ms
  express:router:layer new '/' +1ms
  express:router use '/' expressInit +0ms
  express:router:layer new '/' +0ms
```

### Uplinks debug

Uplinks are handled by our library `request` which also offer a way to debug. The debugger will display quite useful information about each request as, headers, method or a URL endpoint.

```
NODE_DEBUG=request npx jest test/unit/store.spec.js
  console.error node_modules/request/request.js:137
    REQUEST { url: 'https://registry.npmjs.org/react',
      method: 'GET',
      headers: 
       { 'If-None-Match': '"5a9a453d-359cd"',
         Accept: 'application/json;',
         'Accept-Encoding': 'gzip',
         'User-Agent': 'npm (verdaccio/3.0.0-beta.2)',
         Via: '1.1 c4491222e1d3 (Verdaccio)' },
      encoding: null,
      gzip: true,
      timeout: 30000,
      callback: [Function] }

 PASS  test/unit/store.spec.js
  StorageTest
    ✓ should be defined (6ms)
    ✓ should fetch from uplink react metadata from nmpjs (149ms)
    ✓ should fails on fetch from uplink metadata from nmpjs (868ms)

```
### Functional test debug

Functional test are were explained above, are a set of 3 precompiled *verdaccio* running before all test are triggered, however, those processes are also ready to be debugged as follows:

#### Display processes output

The process output is hidden by default, otherwise would be too verbose, to enable it you have to use `VERDACCIO_DEBUG=true` as your environment variable. 
```
➜ VERDACCIO_DEBUG=true npx jest test/functional/index.func.js --runInBand=true --coverage=false

 RUNS  test/functional/index.func.js
Debugger listening on ws://127.0.0.1:55558/199f2ee5-1fbb-489a-afbb-d810db24f346
For help see https://nodejs.org/en/docs/inspector
Debugger listening on ws://127.0.0.1:55557/cdad5840-4874-4622-9da8-2f17935d5eb4
For help see https://nodejs.org/en/docs/inspector
Debugger listening on ws://127.0.0.1:55556/507d3283-39cb-42e8-965e-e847cb93017c
 RUNS  test/functional/index.func.js
 warn --- config file  - /Users/user/projects/verdaccio.git/test/functional/store/config-1.yaml
 warn --- config file  - /Users/user/projects/verdaccio.git/test/functional/store/config-2.yaml
 warn --- config file  - /Users/user/projects/verdaccio.git/test/functional/store/config-3.yaml
 warn --- Plugin successfully loaded: auth-memory
 warn --- Plugin successfully loaded: auth-memory
 warn --- Plugin successfully loaded: ../fixtures/plugins/middlewares
 RUNS  test/functional/index.func.js
 warn --- http address - http://localhost:55552/ - verdaccio/3.0.0-beta.2
 warn --- http address - http://localhost:55551/ - verdaccio/3.0.0-beta.2
 warn --- http address - http://localhost:55553/ - verdaccio/3.0.0-beta.2
 info <-- 127.0.0.1 requested 'GET /-/_debug'
 info <-- 127.0.0.1 requested 'GET /-/_debug'
 http <-- 200, user: undefined(127.0.0.1), req: 'GET /-/_debug', bytes: 0/313
 info <-- 127.0.0.1 requested 'PUT /-/user/org.couchdb.user:test/-rev/undefined'
 info <-- 127.0.0.1 requested 'GET /-/_debug'
 http <-- 200, user: undefined(127.0.0.1), req: 'GET /-/_debug', bytes: 0/313
 http <-- 200, user: undefined(127.0.0.1), req: 'GET /-/_debug', bytes: 0/313
 info <-- 127.0.0.1 requested 'PUT /-/user/org.couchdb.user:test/-rev/undefined'
 info <-- 127.0.0.1 requested 'PUT /-/user/org.couchdb.user:test/-rev/undefined'
 http <-- 201, user: test(127.0.0.1), req: 'PUT /-/user/org.couchdb.user:test/-rev/undefined', bytes: 149/85
 http <-- 201, user: test(127.0.0.1), req: 'PUT /-/user/org.couchdb.user:test/-rev/undefined', bytes: 149/85
 http <-- 201, user: test(127.0.0.1), req: 'PUT /-/user/org.couchdb.user:test/-rev/undefined', bytes: 149/85
```
#### Processes debugging 

There are a few requirements you need to fullfil to be able to debug those processes. By default run on ports `127.0.0.1:55556`, `127.0.0.1:55557` and `127.0.0.1:55558`.

![](https://github.com/juanpicado/dev-notes/raw/master/node-debug-devtool.png)

You must specify network endpoint and the tool will connect then as soon you run the test. 

![](https://github.com/juanpicado/dev-notes/raw/master/node-debug-devtool2.png)

> The very first time you don't have breakpoints, but, after running them once the Developer Tools will remember previous breakpoints and run a second time will stop in the selected place. I recommend first use an IDE to stop the test and give some time DevTools to catch the debug processes.

Each process has a custom name, so, it's easy to match which process you want to inspect.

![](https://github.com/juanpicado/dev-notes/raw/master/verdaccio-processes-debug.png)

If you write `process` in the console, the output will tells you which process are you debugging. 

![](https://github.com/juanpicado/dev-notes/raw/master/verdaccio-debug-devtools.png)