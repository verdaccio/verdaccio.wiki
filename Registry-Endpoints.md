This table resume the list of `npm` endpoints supported by Verdaccio

| command        | endpoint           | HTTP Verb  | Supported  |
| ------------- |:-------------:| -----:|-----:|
| whoami        | /-/whoami     | GET |  Yes |
| publish       | /:package/:_rev?/:revision? | PUT |  Yes |
| unpublish     | /:package/-/:filename/-rev/:revision | DELETE |  Yes |
