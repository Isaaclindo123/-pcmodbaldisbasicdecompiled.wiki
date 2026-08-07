# Welcome to Spoiler wiki
In this wiki, we speak to the "payloads" of the [jokevirus](https://docs.trendmicro.com/all/ent/imsec/v1.6/en-us/imsec_1.6_olh/Joke-Programs.html) of the exe file in odds, all of the code in the odds folder and all textures and sfxs that I changed.

# About the exe and the joke virus
The exe (made in python) is executed by a file in the source code of the baldi, called GameController.cs (or like this) and this exe, execute 1 file in [vbscript](https://en.wikipedia.org/wiki/VBScript) that execute more 2 files. The first is the YFAE.vbs and error.vbs & l.mp3 is the 2 files.

## Codes
Here the file code in the odds


### YFAE.vbs
```vbs
Set voz = CreateObject("SAPI.SpVoice")
Set Sh = CreateObject("WScript.Shell")
Set p = CreateObject("WMPlayer.OCX")
Sh.CurrentDirectory = CreateObject("Scripting.FileSystemObject").GetParentFolderName(WScript.ScriptFullName)

MsgBox "Your files are in risk, pay 2500$ to isaac.legalzim10@gmail.com to unlock your files", 16, "Oops.."
voz.Speak "Oops.. Your files are in risk, pay 2500$ to isaac.legalzim10@gmail.com to unlock your files"
p.URL = CreateObject("Scripting.FileSystemObject").GetParentFolderName(WScript.ScriptFullName) & "\l.mp3"
p.controls.play
While p.playState <> 1 : WScript.Sleep 100 : Wend
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"
Sh.Run "error.vbs"

```

### error.vbs

```vbs
MsgBox "HAHAHAHAHAHAHAHAHAHAHHAAHAHAHHAHAHAHAHAHHAHAHAHAHAHAHAH", 16, "you is f*cked"
```

# About the textures (images)
Some textures is altered in the game, and sfxs.


The textures and sfxs is anexed [here](https://github.com/user-attachments/files/30841701/texturesandsfxs.zip), at zip file

And is that!!!

# Caption
```
w = Wiki (version)
```

# Commits

```diff
- w.1.0 Inicial edition
- w.1.0.1 Added a caption and versions
+ w.1.0.2 Added more info about the wiki
```



