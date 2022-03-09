##  Kurzanleitung
**Wichtig: Siehe untere Abschnitte**
1. Mac Installation
2. dotfiles klonen (commandline tools werden installiert) 
3. dotfiles ggf anpassen
4. gitconfig ggf anpassen
5. Im Mac Appstore anmelden
6. dotfiles install ausführen
7. 1password einrichten
8. vorhandene ssh keys installieren oder neu erstellen

## Repositories klonen
Für die folgenden Befehle ist es wichtig, dass du dich in deinem Homeverzeichnis befindest. Starte dazu ein neues Terminal (cmd+space und anschliessend «Terminal» eingeben).
Nehmen wir an, dein Username ist «USERNAME». Mit dem folgenden Befehl landest du immer in deinem Homeverzeichnis «/Users/USERNAME»:

`cd`
cd ist ein Kurzbefehl, mit dem du im Terminal Ordner wechseln kannst (change directory)


### Dotfiles
Als Basis für dein Setup dient Kuschti's Dotfiles. 
Hierbei handelt es sich um eine Grundkonfiguration.
Du kannst dir eine Kopie auf deinen Rechner ziehen, indem du den folgenden Befehl ausführst.

Beim ersten mal wird darauf Hingewiesen das der git Befehl die Command Line Developer Tools benötigt und diese installiert werden müssen. Danach nochmals den git clone Befehl ausführen.

`git clone --depth 1 https://github.com/kuschti/dotfiles.git ~/dotfiles`
Die Option --depth 1 besagt, dass du nur den letzten Commit als History bei dir lokal hast

### Apps
Du hast auch die Möglichkeit deine Installation anzupassen. In der Datei laptop.local siehst du die ganzen Apps, die auf deinem Rechner installiert werden.
**INFO:** Wenn du Anpassungen an den dotfiles vornimmst, ist es wichtig, dass du diese Anpassungen nur in den Dateien machst, welche auf .local enden.

### gitconfigs
Bevor es nun richtig losgeht, musst du je nachdem noch die .gitconfig anpassen. 
Erstelle dazu in deinem Benutzerverzeichnis eine Datei .gitconfig.local und eventuell .gitconfig-xyz
In diesen kannst du dann spezifische settings handhaben, wie z.B. den git user.

## Time for some action
Zuerst im Mac Appstore anmelden

Somit hast du alle notwendigen Dateien, die dein System konfigurieren. 
Um nun das Skript laufen zu lassen, führe folgende Befehle aus.
`sh ~/dotfiles/install 2>&1 | tee ~/dotfiles/dotfiles.log`

Dieser Befehl führt die Datei install in deinem Ordner `~/dotfiles` aus, und logt den Output in die Datei dotfiles.log, welche sich ebenfalls im Ordner `~/dotfiles` befindet.
Das Tilde-Zeichen ~ ist ein Kurzbefehl für dein Home-Verzeichnis `/Users/USERNAME`

Es wird wahrscheinlich mehrmals nach dem Passwort gefragt. Das Script sollte man mehrmals laufen lassen da vieles Abhängigkeiten hat.

### Dotfiles installieren
erstmals
env RCRC=$HOME/dotfiles/rcrc rcup
Danach können die dotfiles mit rcup jeweils neu im home Verzeichnis verlinkt

Danach nochmals  install ausführen.

## Customization

### SSH Config
Vielleicht ist dir aufgefallen, dass wir bis anhin die Repositories mit https geklont haben. In Zukunft verwenden wir dafür SSH. Auf GitHub findest du eine [Anleitung](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/), wie du einen SSH Key erstellen kannst.
Anschliessend musst du den neu erstellten Key deinem Benutzeraccount auf GitHub hinzufügen. Folge der [Anleitung](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/) auf GitHub.

Wenn du den Key hinzugefügt hast, kannst du mit folgendem Befehl die Verbindung zu GitHub überprüfen:
`ssh -T git@github.com`

Die Ausgabe sieht dann wie folgt aus:
`Hi USERNAME! You've successfully authenticated, but GitHub does not provide shell access.`

### existierenden ssh key verwenden:
Evt. aus 1Password die keys in das Verzeichnis ~/.ssh kopieren
keys zum agent hinzufügen
`$ ssh-add --apple-use-keychain ~/.ssh/id_rsa`

### Software einrichten
* 1Password einrichten
* Google Drive einrichten
* Alfred starten und sync einrichten (~/Google Drive/Apps/Alfred)
* Fonts aus Google Drive installieren
* Magnet starten
* Dato starten und konfigurieren
* Synology Drive konfigurieren
* Firefox & Brave einrichten
* Google Account einrichten
* SSH einrichten
* CSS (Citrix installieren & VPN)
* Software manuell installieren: Bitdefender
* Hazel mit Sync Settings konfigurieren
* Creative Cloud einrichten
* * im /user/local/Caskroom/… manuell den installer öffnen
* * Lightroom installieren
* Jetbrains Toolbox starten
  * Webstorm
  * IntelliJ
* Apps konfigurieren
  * VS Code Sync
  * Webstorm Sync
  * Alfred Sync einrichten

### Links
https://www.jurnalanas.com/node-js-mac-m1/
