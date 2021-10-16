This document aims to help how to debug verdaccio. The faster way is using [Visual Code](https://code.visualstudio.com/). 

## Debugging in production

### With npm installation

1. Figure out where is installed verdaccio
```
which verdaccio
/home/xxxx/.nvm/versions/node/v14.17.4/bin/verdaccio
```
2. Run the inspector with verdaccio
```
node --inspect /home/xxxx/.nvm/versions/node/v14.17.4/bin/verdaccio
```
3. Attach the debugger, it could be with chrome via `chrome://inspect/#devices` or [Visual Code](https://code.visualstudio.com/Docs/editor/debugging#_launch-versus-attach-configurations).

 ![debugging](https://cdn.verdaccio.dev/website/debugging.png)


### With Docker

> We need to figure out how to debug from a docker instance is running via Node.js inspector, help is welcome here.

//TBA


## Debugging with `debug`

Verdaccio uses `debug` to get more verbose detail what's happening on the server.

```
DEBUG=verdaccio node /home/xxxx/.nvm/versions/node/v14.17.4/bin/verdaccio
or
DEBUG=verdaccio verdaccio
```

## Debugging source code

In version `5.x (branch)` just run

```
yarn 
yarn start
```

In version `6.x` (master branch`):

This version is based in modules, so `build` step is required for debug.

```
pnpm install
pnpm build 
pnpm debug
```

both options uses behind the hoods uses `babel-node` `--inspect`, the next step is attach the debugger, we have two options:

## Visual Code 

We have a ready configuration just to play and debug within the folder `.vscode`. The configurations are the following:

Creates a debug configuration like:

```
{
  "name": "Attach",
  "port": 9229,
  "request": "attach",
  "skipFiles": [
    "<node_internals>/**"
  ],
  "type": "pwa-node"
},
```

and then run it and the debugger will connect, it is ready to debug.

![Visual Code Debugging](https://user-images.githubusercontent.com/558752/52713803-93a35480-2f98-11e9-975c-5471d7bee9a6.png)


## Chrome Dev Tools

If you want to use Chrome Dev Tool instead, that's also possible, run the following code in your terminal (UNIX).

Go to `chrome://inspect/#devices` in your Chrome and click on *Open Dedicated DevTools for Node*. 

![screen shot 2019-02-14 at 6 56 10 am](https://user-images.githubusercontent.com/558752/52765844-a44ddc00-3025-11e9-84ec-e6845dc9bc0d.png)

Add a new connection `localhost:xxxx` and the tool will attach automatically to the process triggered above. Happy debugging.

<img width="1552" alt="screen shot 2019-02-14 at 6 54 38 am" src="https://user-images.githubusercontent.com/558752/52765786-6a7cd580-3025-11e9-8dc0-8fe3fbaeda2f.png">
