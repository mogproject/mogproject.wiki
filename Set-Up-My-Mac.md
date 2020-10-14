# Mac環境構築メモ

## Mac OS

### System Preferences

* Displays
  * Arrangement
    Apply to dual monitor.
* Mission Control
  * Show Dashboard as a space: OFF
  * Automatically rearrange Spaces based on most recent use: OFF
  * Hot Corners
     * top-left: Launchpad
     * bottom-left: Dashboard
     * top-right: Notification Center
* Language & Text
  * Input sources
    Enable Kotoeri.
* Mouse
  * Scroll direction: natural: OFF
    For using mouse.
* Security & Privacy
  * General -> Allow applications downloaded from: Anywhere
* Keyboard
  * Modifier keys...
    Option -> Command, Command -> Option
* Sharing
  * Computer Name
* Dock
  * Position on screen: Left
* User
  * NAS <- smb://...
  * Advanced Option
     * /bin/zsh


## Installing

### Dropbox

### iTerm2

### Firefox

#### about:config

* browser.search.openintab: false -> true
* browser.tabs.closeWindowWithLastTab: true -> false
* browser.tabs.warnOnClose;false: true -> false
* mousewheel.default.delta_multiplier_y: 100 -> 500

#### Add-ons

* Adblock Plus
* AutoPagerize
* Make Link
* Open Link in New Tab
* Pocket
* Speed Dial
* Text Link
* KeySnail (init file is in Dropbox)
  * Dark Theme
  * bmany
  * Builtin command as Ext
  * Caret hint
  * github helper
  * HoK
  * Keybind helper
  * Option key as meta key (modified)
  * Set Mac
  * Tanything
  * Yet Anather Twitter Client Keysnail

### KeyRemap4MakBook

* copy to ~/Library/Application Support/KeyRemap4MakBook/private.xml

### PCKeyboardHack

## Shell work

```
$ echo '. /Dropbox/config/_zshrc' > ~/.zshrc
$ mkdir ~/proj
$ sudo su - 
### # ln -s /Users/user/proj /proj
### # ln -s /Users/user/Dropbox /Dropbox
# nvram SystemAudioVolume=%80    #### Disable startup chime
# exit
```

- `/etc/synthetic.conf` (Mac 10.15-)

```
proj    Users/master/proj
Dropbox Users/master/Dropbox
```

### Alfred (キーボードランチャー)
http://www.alfredapp.com/

### BetterTouchTool

### Skitch

### Thunderbird

### JDK 7

### Update OS

### XCode

Preferences -> Downloads -> Command Line Tool (Install)

## HomeBrew

* git
* wget
* sbt
* tmux
* redis
* scala

### Python

```
sudo pip install pep8
sudo pip install pycrypto
```

## Editor/IDE
### Emacs

* Installation

```
$ brew install emacs
```

* Link to Dropbox
```
$ ln -s $DROPBOX_DIR/bin/config/_emacs.d/ ~/.emacs.d
```

### Intellij IDEA
### Eclipse (optional)
### CheatSheet
### Keynote