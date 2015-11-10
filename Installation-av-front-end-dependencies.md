## Installation av front-end

### Linux? Kör detta först för att skaffa gem
````bash
    sudo apt-get install ruby-full
````

### SASS
Installera genom att köra 

````bash
    sudo gem install -n /usr/local/bin sass
````

### Node
Ladda ner och installera [NodeJS](https://nodejs.org "Node JS")

````bash
    sudo apt-get install nodejs-legacy
````



### Node package manager (NPM)
Följer med NodeJS. Efter installation av NodeJS kan du kontrollera och uppgradera till senaste versionen med:   

```Bash
sudo npm install npm -g

```

### Grunt
Installera en global version av Grunt's Command Line Interface (CLI)

````Bash
sudo npm install -g grunt-cli
````

### Package dependencies
NPM använder sig av en fil som heter `package.json` för konfiguration. Där finns lite information om projektet och vilka paket som projektet beror av. Denna gör det enkelt att lokalt installera alla de paket som krävs för projektet.

För att installera de moduler som finns definerade i `package.json` skriver man

````Bash
sudo npm install
````

### SASS libraries

# TODO: Add more specific installation of Bitters, Neat

````Bash
sudo gem install bitters
bitters install
````


Vill du installera egna moduler görs detta genom kommandot
````Bash
npm install <module> --save-dev
````

Detta lägger också till paketet till devDependencies i `package.json`