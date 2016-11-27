Follow this instructions to configure a SSL certificate to serve NPM registry under HTTPS.

* Update the listen property in your  `~/.config/verdaccio/config.yalm`: 

````
listen: 'https://your.domain.com/'
````
Once you update the listen and try to run verdaccio again will ask for certificates.

* Generate your certificates

````
$ openssl genrsa -out ~/.config/verdaccio/sinopia-key.pem 2048
 $ openssl req -new -sha256 -key ~/.config/verdaccio/sinopia-key.pem -out ~/.config/verdaccio/sinopia-csr.pem
 $ openssl x509 -req -in ~/.config/verdaccio/sinopia-csr.pem -signkey ~/.config/verdaccio/sinopia-key.pem -out ~/.config/verdaccio/sinopia-cert.pem
````

3. Edit your config file `~/.config/verdaccio/config.yalm` an add the following section

````
https:
  key: ~/.config/verdaccio/server.key
  cert: ~/.config/verdaccio/server.crt
````
* Run verdaccio
* Open the browser and load `https://your.domain.com/`

This instructions are mostly valid under OSX and Linux, on Windows the paths will vary but, the steps are the same.
