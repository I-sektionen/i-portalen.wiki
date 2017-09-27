# [I-portalen](http://i-portalen.se)
## Innehåll
- [Sätt upp utvecklingsmiljön (Ubuntu 14.04)](#s-tt-upp-utvecklingsmilj-n-ubuntu-14-04)
  - [Installera beroenden](#installera-beroenden)
  - [Installera Pycharm](#installera-pycharm)
  - [Skapa en virtuel miljö](#skapa-en-virtuel-milj)
  - [Klona ner gitprojektet](#klona-ner-gitprojektet)
  - [Installera beroenden till miljön](#installera-beroenden-till-milj-n)
  - [Konfigurera din lokala databas](#konfigurera-din-lokala-databas)
  - [Ställ in Pycharm](#st-ll-in-pycharm)
- [Sätt upp miljö på Mac](#s-tt-upp-utvecklingsmilj-p-mac)
- [Sätt upp miljö på Windows 10](#s-tt-upp-utvecklingsmilj-p-windows)
- [Pycharm tips](#pycharm-tips)
- [Länkar](#l-nkar)
  
 
## Sätt upp utvecklingsmiljön (Ubuntu 14.04)
### Installera beroenden 

Kör följande kommandon:

```Bash
sudo apt-get update
sudo apt-get install java-common openjdk-7-jdk sqlite3 git python-pip python3-pip npm nodejs-legacy libmysqlclient-dev -y
sudo apt-get install libtiff5-dev libjpeg8-dev zlib1g-dev libfreetype6-dev liblcms2-dev libwebp-dev tcl8.6-dev tk8.6-dev python-tk -y
sudo apt-get install mysql-server-5.6 -y
sudo pip install virtualenvwrapper
sudo pip3 install virtualenvwrapper
sudo npm install -g bower
```

Skapa sedan en mapp ".envs" i din hemmapp genom kommandot `mkdir ~/.envs` i terminalen. 
 
Öppna __.bash_aliases__ förslagsvis i terminalen med `nano .bash_aliases` och klistra in följande:
```
export WORKON_HOME=~/.envs
source /usr/local/bin/virtualenvwrapper.sh
```

Stäng terminalen och öppna en ny när du sparat det för att läsa in ändringarna.

### Installera Pycharm
  1. Skapa studentkonto och ladda ner Pycharm från: https://www.jetbrains.com/student/
  1. Extrahera mappen på valfritt ställe förslagsvis i en mapp "program" i hemmappen
  1. Navigera till mappen bin i pycharm och kopiera sökvägen.
  1. Öppna __.bash_aliases__ förslagsvis i terminalen med `nano .bash_aliases`. och klistra in följande, glöm inte att ändra sökvägen till pycharm om ni sparat den någon annan stans: `alias pycharm='sh ~/program/pycharm/bin/pycharm.sh'`  

### Skapa en virtuel miljö

Skapa en virtualenv med: `mkvirtualenv --python=/usr/bin/python3 i-portalen`
  
OBS: _Ska du jobba med I-sektionen byter du namn på din virtuella miljö till 'isektionen'_

Använd sedan `workon i-portalen` för att öppna miljön och `deactivate` för att stänga den.

### Klona ner gitprojektet
1. Skapa en mapp: `mkdir ~/repos`
1. Navigera in i mappen: `cd ~/repos`
1. Klona projektet*: `git clone https://github.com/I-sektionen/i-portalen.git`

OBS: _Ska du jobba med I-sektionen klonar du istället ned isektionen.git_

  *Fungerar det inte har du förmodligen inte lagt in din sshnyckel:
     1. `ssh-keygen -t rsa -C "$your_email"`
     2. `cat ~/.ssh/id_rsa.pub`
     3. Kopiera nyckeln och klistra in här: https://github.com/settings/ssh
1. Checka ut lämplig branch ex. `git checkout development`

### Installera beroenden till miljön
```
workon i-portalen
cd ~/repos/i-portalen/
pip install -r requirements.txt
```

### Konfigurera din lokala databas
1.  Starta mysql i en terminal: `mysql -u root -p`
2.  Skriv in ditt lösenord och logga in.
3.  Skapa databasen: `CREATE DATABASE django_iportalen CHARACTER SET UTF8;`
4.  Skapa en mysql användare med rätt behörigheter:
```
CREATE USER '<namn>'@'localhost' IDENTIFIED BY '<lösenord>';
GRANT ALL PRIVILEGES ON django_iportalen.* TO <namn>@localhost;
GRANT ALL PRIVILEGES ON test_django_iportalen.* TO <namn>@localhost;
```
*OBS: <namn> och <lösenord> som står i koden ovan måste bytas ut till något godtyckligt. Dock utan mellanslag i namn eller lösenord!

5.  Kopiera filen `i-portalen/wsgi/iportalen_django/iportalen/mysql_credentials.example` och spara den nya som `i-portalen/wsgi/iportalen_django/iportalen/mysql_credentials`
    Skriv in valt namn och lösenord (alltså <namn> och <lösenord> ovan) i den nya filen och se till att ta bort det som är skrivet så att filen blir på formen:
    ```
    host localhost
    port 3306
    user django_iportalen
    password top_secret_password
    ```

6.  Migrera din databas. Hitta filen manage.py. Se därefter till att ha aktiverat din python miljö i terminalen du arbetar i (`workon i-portalen`). Skriv sedan:
    ```python managey.py migrate```
    Då skapas alla tabeller och relationer i databasen.

7.  Om du vill kan du skapa en superanvändare på din lokala miljö:
    ```python manage.py createsuperuser```
    Följ instruktionerna. 
    

### Ställ in Pycharm
1. Starta pycharm med `pycharm` från terminalen.
1. Öppna i-portalen projektet.
1. Öppna settings, __File->Settings...__
1. Under __>Project: i-portalen__ klickar du på __Project interpreter__ och sedan på kugghjulet i högra hörnet och väljer __Add Local__ i sökfältet klistrar ni in `~/.envs/i-portalen/bin/python` om den inte hittar så får du navigera till `/home/användarnamn/.envs/i-portalen/bin/` och klicka på `python` själv.
1. Klicka sedan på __>Languages & Frameworks__ i vänster menyn och sedan på django.
1. Kryssa i __Enable Django Support__ och fyll i följande:
  * Django project root: `~repos/i-portalen/wsgi/iportalen_django`
  * Settings: `iportalen/settings.py`
  * Manage script: `manage.py`
1. Klicka sedan på OK.
1. Starta Django-servern med `Ctrl + Alt + R` och skriv `runserver`
1. __Happy coding__

TODO: Updatera ovan, test måste köras med `option:` ``-t ..`` 

## Sätt upp utvecklingsmiljö på Mac

### Installera homebrew
1. Ladda ner homebrew genom att köra följande rad i terminalen  
``` bash
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
1. I terminalen: ``brew update``
1. Kör också en `` brew doctor `` för att kolla om något gått verkligt snett. Är det bara `` warning `` brukar det vara lugnt.

### Installera python 3
`` brew install python3 ``
### Ladda ner Pycharm
 1. Skapa studentkonto och ladda ner Pycharm från: https://www.jetbrains.com/student/
  1. Extrahera mappen på valfritt ställe förslagsvis i en mapp "program" i hemmappen
  1. Navigera till mappen bin i pycharm och kopiera sökvägen.
  1. Öppna __.bash_aliases__ förslagsvis i terminalen med `nano .bash_aliases`. och klistra in följande, glöm inte att ändra sökvägen till pycharm om ni sparat den någon annan stans: `alias pycharm='sh ~/program/pycharm/bin/pycharm.sh'`  

### Klona ner projektet
1. Skapa en mapp: `mkdir ~/repos`
1. Navigera in i mappen: `cd ~/repos`
1. Klona projektet*: `git clone https://github.com/I-sektionen/i-portalen.git`

OBS: _Ska du jobba med I-sektionen klonar du istället ned isektionen.git_

  *Fungerar det inte har du förmodligen inte lagt in din sshnyckel:
     1. `ssh-keygen -t rsa -C "$your_email"`
     2. `cat ~/.ssh/id_rsa.pub`
     3. Kopiera nyckeln och klistra in här: https://github.com/settings/ssh
1. Checka ut lämplig branch ex. `git checkout development`


### Konfigurera din lokala databas
1. I terminalen skriv ``brew install mysql``
2. Start din mysql server genom att skriva ``mysqld`` i terminalen. Detta fönster går nu att stänga, trots att den klagar på att process ska stängas. (Du kommer att behöva starta din mysql server med ``mysqld`` varje gång du har startat om din dator)
3. Följ sedan instruktionerna för ubuntu.

**-Instruktioner för Ubuntu** (_bör tas med en nypa salt och en näve påhittighet_)

1.  Starta mysql i en terminal: `mysql -u root -p`
2.  Skriv in ditt lösenord och logga in.
3.  Skapa databasen: `CREATE DATABASE django_iportalen CHARACTER SET UTF8;`
4.  Skapa en mysql användare med rätt behörigheter:
```
CREATE USER '<namn>'@'localhost' IDENTIFIED BY '<lösenord>';
GRANT ALL PRIVILEGES ON django_iportalen.* TO <namn>@localhost;
GRANT ALL PRIVILEGES ON test_django_iportalen.* TO <namn>@localhost;
```
*OBS: <namn> och <lösenord> som står i koden ovan måste bytas ut till något godtyckligt. Dock utan mellanslag i namn eller lösenord!

5.  Kopiera filen `i-portalen/wsgi/iportalen_django/iportalen/mysql_credentials.example` och spara den nya som `i-portalen/wsgi/iportalen_django/iportalen/mysql_credentials`
    Skriv in valt namn och lösenord (alltså <namn> och <lösenord> ovan) i den nya filen och se till att ta bort det som är skrivet så att filen blir på formen:
    ```
    host localhost
    port 3306
    user django_iportalen
    password top_secret_password
    ```

6.  Migrera din databas. Hitta filen manage.py. Se därefter till att ha aktiverat din python miljö i terminalen du arbetar i (`workon i-portalen`). Skriv sedan:
    ```python managey.py migrate```
    Då skapas alla tabeller och relationer i databasen.

7.  Om du vill kan du skapa en superanvändare på din lokala miljö:
    ```python manage.py createsuperuser```
    Följ instruktionerna. 
    



### Skapa virtuell miljö
1. Starta Pycharm och öppna projektet (repot) genom ``File > Open``
2. Öppna ``Preferences ⌘, `` för Pycharm
3. Välj `` Project [namn på repot] -> Project interpreters ``
4. Klicka på kugghjulet vid `` Project interpreter `` och välj `` Create virtualenv ``
5. Ge miljön ett namn tex. `` iportalen_virtualEnv `` och väl `` base interpreter `` till `` python 3.x ``
6. När det är klart: se till att `` pip `` och `` setuptools `` finns med i din interpreter
7. Öppna valfri fil i projektet, t.ex. setup.py och tryck på "Install Requirments" som kommer upp som en gul popup

**-Kompletera även med instruktionerna för Ubuntu**

1. Starta pycharm med `pycharm` från terminalen.
1. Öppna i-portalen projektet.
1. Öppna settings, __File->Settings...__
1. Under __>Project: i-portalen__ klickar du på __Project interpreter__ och sedan på kugghjulet i högra hörnet och väljer __Add Local__ i sökfältet klistrar ni in `~/.envs/i-portalen/bin/python` om den inte hittar så får du navigera till `/home/användarnamn/.envs/i-portalen/bin/` och klicka på `python` själv.
1. Klicka sedan på __>Languages & Frameworks__ i vänster menyn och sedan på django.
1. Kryssa i __Enable Django Support__ och fyll i följande:
  * Django project root: `~repos/i-portalen/wsgi/iportalen_django`
  * Settings: `iportalen/settings.py`
  * Manage script: `manage.py`
1. Klicka sedan på OK.
1. Starta Django-servern med `Ctrl + Alt + R` och skriv `runserver`
1. __Happy coding__

TODO: Updatera ovan, test måste köras med `option:` ``-t ..`` 




### Om mysqlclient inte går att installer och den klagar på att den inte hittar mysql_config
1. Starta terminalen och skriv ``which mysql_config``, du borde få ut något som är typ ``/usr/local/bin/mysql_config``, skriv då ner detta utan mysql_config, så i detta fall spara ``/usr/local/bin``
2. Ta dig till din virtuella miljö i repot med hjälp av ``cd``, hitta dig in till filen ``activate``, brukar ligga i ``/usr/i-portalenblabla/bin/activate``
3. Redigera denna filen i nano genom att skriva ``nano activate``
4. Ta dig ned till följande den i filen:

```
_OLD_VIRTUAL_PATH="$PATH"
PATH="$VIRTUAL_ENV/bin:$PATH"
export PATH
```

Lägg där till ``PATH="$PATH:/usr/local/bin/"`` innan ``export PATH``. Spara filen genom ctrl+o och enter och gå ur nano med ctrl+x.

5. Starta virtuella miljön genom terminalen med ``source activate``

6. Skriv ``pip install mysqlclient`` för att installera mysqlclient manuellt

7. Avaktivera din virtuella miljö med ``deactivate``

8. Dubbelkolla i PyCharm att din virtuella miljö nu har ``mysqlclient`` installerat

### Configurera django och fixa en lokal server

1. Öppna `` Preferences ⌘, `` för Pycharm
2. Välj `` languages and framwork ``
3. Välj Django och välj följande inställningar. Avsluta med OK:
    - Django project root: `~repos/i-portalen/iportalen`
    - Settings: `iportalen/settings.py`
    - Manage script: ``manage.py``
4. Klicka på dropdown menyn uppe i högra hörnet bredvid play-symbolen och väl `` Edit configurations ``
5. Välj ``+`` sedan ``Django server``
6. Fyll i enligt:
    * Name : `` iportalen ``
    * Interpreter: `` iportalen_virtualEnv ``
    * Working directory: `` /Users/<user>/repos/i-portalen/iportalen ``
7. Klicka på `` Play `` för att kolla om allt fungerar

## Sätt upp en utvecklingsmiljö Windows 10
### Installera beroenden 

1. Installera Git for Windows: https://git-scm.com/download
    - Rekommenderat att välja "Use git from CMD" vid val
    - Välj förvalda inställningar i övrigt
1. Installera Python: https://www.python.org/downloads/windows/
    - Välj senaste versionen av Python 3
    - Välj "Executable installer"
    - Välj x86-64 om din processor matchar den beskrivna typen, välj x86 annars. Välj x86 om du är osäker.
1. Installera MySQL: https://dev.mysql.com/downloads/windows/installer/5.7.html
    - Välj mysql-installer-community
    - Det räcker att installer MySQL server
    - Välj development machine vid installation
    - Spara lösenordet, det används varje gång du startar MySQL
1. [Front end] Installera NodeJS: https://nodejs.org/en/
    - Ladda ner den rekommenderade versionen
    - Välj rekommenderade inställningar

### Installera Pycharm
  1. Skapa studentkonto och ladda ner Pycharm från: https://www.jetbrains.com/student/
  1. Extrahera mappen på valfritt ställe förslagsvis i en mapp "program" i hemmappen
  1. Navigera till mappen bin i pycharm och kopiera sökvägen.
  1. Öppna __.bash_aliases__ förslagsvis i terminalen med `nano .bash_aliases`. och klistra in följande, glöm inte att ändra sökvägen till pycharm om ni sparat den någon annan stans: `alias pycharm='sh ~/program/pycharm/bin/pycharm.sh'`  

### Skapa en virtuel miljö

1. Starta Command Prompt (CMD) som administratör
2. Installera virtuella miljön med följande kommandon:
```
pip install virtualenvwrapper
pip3 install virtualenvwrapper
mkvirtualenv i-portalen
```
  
Använd sedan `workon i-portalen` för att öppna miljön och `deactivate` för att stänga den.

### Klona ner gitprojektet
1. Skapa mappen \Repos i: C:\Användare\<din användare>\Repos
1. Navigera in i mappen med GIT Bash eller CMD
    - I CMD och Bash navigerar du framåt med `cd <Mappnamn>`
    - CMD navigerar bakåt med `cd ..\` , Bash med `cd ../`
    - CMD startas som standard i `system32`, så det blir det alltså `cd ..\..\Användare\<din användare>\Repos`
    - Git BASH startar som standard i <din användare>, kommandot blir alltså `cd Repos`
1. Klona projektet*: `git clone https://github.com/I-sektionen/i-portalen.git`
   OBS: _Ska du jobba med I-sektionen klonar du istället ned isektionen.git_
  *Fungerar det inte har du förmodligen inte lagt in din sshnyckel:
     1. `ssh-keygen -t rsa -C "$your_email"`
     2. `cat ~/.ssh/id_rsa.pub`
     3. Kopiera nyckeln och klistra in här: https://github.com/settings/ssh
1. Checka ut lämplig branch ex. `git checkout development`

### Installera beroenden till miljön
Starta CMD som administratör
```
workon i-portalen
cd ..\..\Användare\<din användare>\Repos\i-portalen
pip install -r requirements.txt
```

### Konfigurera din lokala databas
1.  Starta programmet MySQL Command Line Client
2.  Skriv in ditt lösenord och logga in.
3.  Skapa databasen: `CREATE DATABASE django_iportalen CHARACTER SET UTF8;`
4.  Skapa en mysql användare med rätt behörigheter:
```
CREATE USER '<namn>'@'localhost' IDENTIFIED BY '<lösenord>';
GRANT ALL PRIVILEGES ON django_iportalen.* TO <namn>@localhost;
GRANT ALL PRIVILEGES ON test_django_iportalen.* TO <namn>@localhost;
```
OBS: <namn> och <lösenord> som står i koden ovan måste bytas ut till något godtyckligt. Dock utan mellanslag i namn eller lösenord!

5.  Kopiera filen `i-portalen/wsgi/iportalen_django/iportalen/mysql_credentials.example` och spara den nya som `i-portalen/wsgi/iportalen_django/iportalen/mysql_credentials`
    Skriv in valt namn och lösenord (alltså <namn> och <lösenord> ovan) i den nya filen och se till att ta bort det som är skrivet så att filen blir på formen:
    ```
    host localhost
    port 3306
    user <namn>
    password <lösenord>
    ```

6.  Migrera din databas. Navigera till i-portalen\wsgi\iportalen_django där filen manage.py finns. Se därefter till att ha aktiverat din python miljö i terminalen du arbetar i (`workon i-portalen`). Skriv sedan:
    ```python manage.py migrate```
    Då skapas alla tabeller och relationer i databasen.

7.  Om du vill kan du skapa en superanvändare på din lokala miljö:
    ```python manage.py createsuperuser```
    Följ instruktionerna. 
    

### Ställ in Pycharm
1. Starta pycharm.
1. Öppna i-portalen projektet.
1. Öppna settings, __File->Settings...__
1. Under __>Project: i-portalen__ klickar du på __Project interpreter__ och sedan på kugghjulet i högra hörnet och väljer __Add Local__ i sökfältet. Navigera till C:\Användare\<din användare>\Envs\i-portalen\Scripts och välj `python.exe`
1. Klicka sedan på __>Languages & Frameworks__ i vänster menyn och sedan på django.
1. Kryssa i __Enable Django Support__ och fyll i följande:
  * Django project root: `~repos\i-portalen\wsgi\iportalen_django`
  * Settings: `iportalen\settings.py`
  * Manage script: `manage.py`
1. Klicka sedan på OK.
1. Starta Django-servern med `Ctrl + Alt + R` och skriv `runserver`
1. __Happy coding__


## Pycharm tips
* Istället för att använda __Git__ terminalen kan man i menyn under __VCS->Git__ använda det inbyggda stödet i Pycharm.


Jag har ett tips till er som precis som jag har lite svårt att komma ihåg att lägga till migrationerna i git:
* I PyCharm klickar ni på Settings/Preferences
* I menyn till vänster klickar ni på Tools > File Watchers
* Klicka på det gröna krysset i höger hörn och välj <custom>.
  Name: `Migrations`
  File type: `Python`
* Klicka på de 3 prickarna bredvid Scope
* I det nya fönstret klickar ni på det gröna pluset i vänster hörn.
* Välj Local
* Döp den till migrations
* I Patterns fältet skriver du följande:
   
   ```file[i-portalen]:wsgi/iportalen_django/*/migrations/*```
* Klicka OK
* Se till att det står migrations i Scope nu.
* I programrutan skriver du:

   ```git```
* i argumentsrutan skriver du:

   ```add $FilePathRelativeToProjectRoot$```
* Klicka på Other Options
* I rutan Working directory skriver du:

   ```$ProjectFileDir$```
* Klicka sedan på OK
* Se till att Migrations är i kryssat i listan med file watchers.

Nu kommer pycharm automatiskt lägga till alla pythonfiler som skapas i migrations mapparna i git.


Resten löser sig på vägen.


## Statiskt innehåll
Javascript, css och annat statiskt innehåll kan läggas till genom att i appen det statiska tillhör så skapas en undermapp 'static' i den läggs ytterligare en mapp med samma namn som appen. Tex: `event/static/event`. Statiskt innehåll som inte hör till någon speciell app kan läggas direkt i wsgi/static. 


## Länkar
* Rekommenderad Django tutorial: https://docs.djangoproject.com/en/1.8/intro/install/
* Cheat Sheet: http://www.mercurytide.co.uk/media/resources/django-cheat-sheet-a4.pdf
 