for IntelliJ IDEA Ultimate Edition

## VM Options
* /Applications/IntelliJ\ IDEA\ 12.app/bin/idea.vmoptions

```
-Xms512m
-Xmx1024m
-XX:MaxPermSize=512m
-ea
-server
-XX:+DoEscapeAnalysis
-XX:+UseCompressedOops
-XX:+UnlockExperimentalVMOptions
-XX:+UseParallelGC
-XX:ReservedCodeCacheSize=96m
-XX:+UseCodeCacheFlushing
-XX:+UseCompressedOops
```

## Plugins
* Scala
* SBT
* Play 2.0 Support
* C/C++
* Python
* CodeGlance
* Grep Console
* IDEAmacs  
  enables 'transpose chars'

## Keymap (copy from 'Emacs')
* Editor Actions
  * Delete to Word End <- Command+D
  * Duplicate Line or Block <- Control+Shift+D
  * Page Up <- Command+V
* Main menu
  * Edit
     * Copy <- Command+W
     * Duplicate Line or Block <- Control+Shift+D
  * Navigate
     * Type Hierarchy <- remove: conflicts with backspace(C-h)
  * Code
     * Completion
         * Basic <- Command+/
         * SmartType <- Command+\
     * Comment with Line Comment <- Control+Shift+/
     * Comment with Block Comment <- Control+Command+/
     * Reformat Code... <- Control+L
  * Run
     * Run with Coverage <- Command+Enter
  * VCS
     * Update Project <- remove: conflicts with transpose chars(C-t)

## Code Style (Project Settings ->)
* Scala
  * Wrapping and Braces
     * Keep when reformatting
         * Simple blocks in one line: F -> T
         * Simple methods in one line: F -> T