> This notes are not valid for branch `5.x` a.k.a Verdaccio 5, please refer to the README file.

> We recommend using or higher:

```
➜ yarn --version
1.21.1
➜ git --version
git version 2.18.0
```
## Install dependencies

```js
yarn install
```

## Compile project

```js
yarn code:build
```
It will generate a transpiled output on `./build/`, this step is needed it whether you want to run using `./bin/verdaccio`

## Run project
```js
yarn dev:start
```
It will execute the application using `babel-node` without the need to transpile the project.

## Scripts

We have a list of scripts that you will use for different kind of tasks, in the following section.
We describe all possible task based on branches.

#### Master branch

The current major version is based on `babel` and `flow`. If you switch from master, be sure to run `yarn install` again.

*Note: Only new scripts in bold*

### Scripts

script | Description
--- | --- |
**flow** | run flow check
**dev:start** | run `babel-node` and transpile code in memory
**code:build** | transpile `verdaccio` with `babel` and  copy transpiled code to `build/`
release | this script is used to generate changelog and raise up the version according the commits messages
prepublish | it ensures before publish the new UI is being generated
test | run all the test `jest`
test:unit | run the unit test
test:e2e | run e2e test
test:functional | run the functional test
test:all | run all test groups (unit, functional and e2e)
pre:ci | specific task for CI, build the UI required for test
pretest | A shortcut for transpile the code
test:ci | run test generating coverage
coverage:publish | publish on `codecov` the coverage (CI task-specific, do not use it)
lint | run the linting for javascript code
build:docker | create a local docker image with `verdaccio`