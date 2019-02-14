This document aims to help how to debug verdaccio. The faster way is using [Visual Code](https://code.visualstudio.com/). 

## Visual Code 

We have a ready configuration just to play and debug within the folder `.vscode`. The configurations are the following:

* **CLI Babel Registry**: It will build the UI and you can debug the original source code without need to transpile it.

![Visual Code Debugging](https://user-images.githubusercontent.com/558752/52713803-93a35480-2f98-11e9-975c-5471d7bee9a6.png)

* **Verdaccio Compiled**: 
If you want to debug the transpiled code this is the target you need to run.
![screen shot 2019-02-14 at 6 49 37 am](https://user-images.githubusercontent.com/558752/52765595-cdba3800-3024-11e9-997a-b5006c469629.png)


## Chrome Dev Tools

If you want to use Chrome Dev Tool instead, that's also possible, run the following code in your terminal (UNIX).

```
BABEL_ENV=registry node --inspect-brk=21092 debug/bootstrap.js -l 0.0.0.0:4873 
```
Go to `chrome://inspect/#devices` in your Chrome and click on *Open Dedicated DevTools for Node*. 

![screen shot 2019-02-14 at 6 56 10 am](https://user-images.githubusercontent.com/558752/52765844-a44ddc00-3025-11e9-84ec-e6845dc9bc0d.png)

Add a new connnection `localhost:21092` and the tool will attach automatically to the process triggered above. Happy debugging.

<img width="1552" alt="screen shot 2019-02-14 at 6 54 38 am" src="https://user-images.githubusercontent.com/558752/52765786-6a7cd580-3025-11e9-8dc0-8fe3fbaeda2f.png">
