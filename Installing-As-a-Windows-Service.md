Loosely based upon the instructions found [here](http://asysadmin.tumblr.com/post/32941224574/running-nginx-on-windows-as-a-service).  I crafted the following and it provided me with a fully working verdaccio service installation:

1. Create a directory for verdaccio 
    * `mkdir c:\verdaccio`
    * `cd c:\verdaccio`
2. Install verdaccio locally (I ran into npm issues with global installs)
    * `npm install verdaccio`
3. Create your config.yaml file in this location (`c:\verdaccio\config.yaml`)
4. Windows Service Setup
    * ## Using NSSM:
        _ALTERNATIVE METHOD_:  (WinSW package was missing when I tried to download it)
        * Download [NSSM](https://www.nssm.cc/download/) and extract
        * Open an administrative command
        * Browse to the nssm extract location
        * Run `nssm install verdaccio`
          At a minimum you must fill in the _Application_ tab Path, Startup directory and Arguments fields.
          Assuming an install with node in the system path and a location of c:\verdaccio the below values will work:
            * Path: `node`
            * Startup directory: `c:\verdaccio`
            * Arguments: `c:\verdaccio\node_modules\verdaccio\lib\cli.js -c c:\verdaccio\config.yaml`

          You can adjust other service settings under other tabs as desired.
          When you are done, click _Install service_ button
        * Start the service `sc start verdaccio`

    * ## Using WinSW
        * As of 2015-10-27, WinSW is no longer available at the below location.  Please follow the Using NSSM instructions above.
        * Download [WinSW](http://repo.jenkins-ci.org/releases/com/sun/winsw/winsw/)
            * Place the executable (e.g. `winsw-1.9-bin.exe`) into this folder (`c:\verdaccio`) and rename it to `verdaccio-winsw.exe`
        * Create a configuration file in `c:\verdaccio`, named `verdaccio-winsw.xml` with the following configuration
`xml
<service>
  <id>verdaccio</id>
  <name>verdaccio</name>
  <description>verdaccio</description>
  <executable>node</executable>
  <arguments>c:\verdaccio\node_modules\verdaccio\lib\cli.js -c c:\verdaccio\config.yaml</arguments>
  <logmode>roll</logmode>
  <workingdirectory>c:\verdaccio\</workingdirectory>
</service>
`

        * Install your service
            * `cd c:\verdaccio`
            * `verdaccio-winsw.exe install`
        * Start your service
            * `verdaccio-winsw.exe start`
Some of the above config is more verbose than I had expected, it appears as though 'workingdirectory' is ignored, but other than that, this works for me and allows my verdaccio instance to persist between restarts of the server, and also restart itself should there be any crashes of the verdaccio process.

    * ## Using IIS
These instructions were written for Windows Server 2012, IIS 8, [Node.js 0.12.3](https://nodejs.org/), [iisnode 0.2.16](https://github.com/tjanczuk/iisnode) and [verdaccio 2.1.0](https://github.com/verdaccio/verdaccio)

* Install IIS
Install [iisnode](https://github.com/tjanczuk/iisnode). Make sure you install prerequisites (Url Rewrite Module & node) as explained in the instructions for iisnode
* Create a new folder in Explorer where you want to host verdaccio. For example `C:\verdaccio`. Save package.json, start.js and web.config in this folder (see below).
* Create a new site in Internet Information Services Manager. You can name it whatever you want. I'll call it verdaccio in these instructions. Specify the path to where you saved all files and a port number.
*  Go back to Explorer and give the user that runs the application pool modify rights to the folder you just created. If you've named the new site `verdaccio` and did not change the app pool, it's running under an ApplicationPoolIdentity and you should give the user `IIS AppPool\verdaccio` modify rights see [instructions](http://www.iis.net/learn/manage/configuring-security/application-pool-identities) if you need help. (You can restrict access later if you want so that it only has modify rights on the `iisnode` and `verdaccio\storage`)
* Start a command prompt and execute the commands below to download verdaccio:
```
cd c:\verdaccio
npm install
```

* Make sure you have an inbound rule accepting TCP traffic to the port in Windows Firewall
* Thats it! Now you can navigate to the host and port that you specified

I wanted the Verdaccio site to be the default site in ISS so I do the following: 

* Set the .npmrc file in c:\users\{yourname}\ has the registry set to "registry=http://localhost/"
* I stopped the "Default Web Site" and only start the site "verdaccio" site in IIS 
* I set the bindings to "http", ip address "All Unassigned" on port 80, ok any warning or prompts

These instructions are based on [Host Sinopia in IIS on Windows](https://gist.github.com/HCanber/4dd8409f79991a09ac75)
I had to tweak my web config as per below but you may find the original from the for mentioned link works better

A default configuration file will be created `c:\verdaccio\verdaccio\config.yaml`

**package.json**

>     {
>       "name": "iisnode-verdaccio",
>       "version": "1.0.0",
>       "description": "Hosts verdaccio in iisnode",
>       "main": "start.js",
>       "dependencies": {
>         "verdaccio": "^1.3.1"
>       }
>     }

**start.js**
>     process.argv.push('-l', 'unix:' + process.env.PORT);
>     require('./node_modules/verdaccio/lib/cli.js');

**web.config**
>     <configuration>
>       <system.webServer>
>     	<modules>
>     		<remove name="WebDAVModule" />
>     	</modules>
>     	
>         <!-- indicates that the start.js file is a node.js application 
>         to be handled by the iisnode module -->
>         <handlers>
>                 <remove name="WebDAV" />
>     			<add name="iisnode" path="start.js" verb="*" modules="iisnode" resourceType="Unspecified" requireAccess="Execute" />
>                 <add name="WebDAV" path="*" verb="*" modules="WebDAVModule" resourceType="Unspecified" requireAccess="Execute" />
>         </handlers>
>     
>         <rewrite>
>           <rules>
>     
>             <!-- iisnode folder is where iisnode stores it's logs. These should 
>             never be rewritten -->
>             <rule name="iisnode" stopProcessing="true">
>               <match url="iisnode*" />
>               <action type="None" />
>             </rule>
>     
>             <!-- Rewrite all other urls in order for verdaccio to handle these -->
>             <rule name="verdaccio">
>               <match url="/*" />
>               <action type="Rewrite" url="start.js" />
>             </rule>
>           </rules>
>         </rewrite>
>     
>         <!-- exclude node_modules directory and subdirectories from serving
>         by IIS since these are implementation details of node.js applications -->    
>         <security>
>           <requestFiltering>
>             <hiddenSegments>
>               <add segment="node_modules" />
>             </hiddenSegments>
>           </requestFiltering>
>         </security>    
>         
>       </system.webServer>
>     </configuration>