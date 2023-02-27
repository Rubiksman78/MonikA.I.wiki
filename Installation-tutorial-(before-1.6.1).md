# Chatting mode

- Go to the Github project: https://github.com/Rubiksman78/MonikA.I
- Go to Releases
<img src="https://cdn.discordapp.com/attachments/1063968734831706217/1063968923382464692/tuto1.png" width=70% height=70%>

- Download `MonikA.I-version.zip` with the drive link for more recent versions and `MonikA.I-game-version.zip`
<img src="https://github.com/Rubiksman78/MonikA.I/blob/main/images/releases_screen.png" width=70% height=70%>

- Unzip game.zip and put it in your DDLC folder, at the same level as the existing game (they have to merge together)
<img src="https://cdn.discordapp.com/attachments/1063968734831706217/1063969077086916618/tuto3.png" width=50% height=50%>

- Unzip MonikA.I-version.zip wherever you want
- Go to MonikA.I-version -> dist -> main -> main.exe and double click the executable
<img src="https://cdn.discordapp.com/attachments/1063968734831706217/1063969321757458592/tuto5.png" width=50% height=50%>


- Explanation of the inputs:
   - ***Email/Password***: your logins for CAI (Email only, won't work if you registered with Google but you can create an account with gmail for instance)
   - ***Choose Character***: the character you want to use from CAI (only 2 choices for now)
   - ***Use Character AI***: use chatbot from CAI or not
   - ***Use Debug Mode***: display browser in case of issues with the connection
   - ***Continue from last chat***: continue from the previous chat on CAI
   - ***Game Path***: the absolute path of your DDLC folder, it should look like `C:\...\DDLC-1.1.1`
   - ***Launch Yourself***: `No` if you want MAS to open automatically, `Yes` if you prefer to launch MAS yourself after the message `Waiting for connection...` appears in terminal (don't need `game_path` in the latter)
   - ***Use Actions***: let Monika take control of the game from the chat. Example: You say "I have to leave sorry", she will understand the sentence and close the game after answering you. (Warning: sometimes if the sentence is ambiguate, an unintended action can be triggered but no affection points are lost anyway)
   - ***Use TTS***: use speech generation with the chatbot
   - ***TTS model***: model used for voice cloning (YourTTS or Tortoise-TTS)
   - ***Use Pygmalion chatbot***: use chatbot from Pygmalion AI running locally (be sure to have setup your GPU before), don't use CAI and Pygmalion at the same time. 
   - ***Pygmalion model***: which model size you want to use for pygmalion chatbot (see this [page](https://github.com/Rubiksman78/MonikA.I/wiki/Install-Pygmalion-locally) for more details about what size is appropriate for you)
   - ***Use Camera***: use webcame emotion detection feature
   - ***Time Intervall For Camera***: time between each webcam capture for when Monika reacts to your emotions
   - ***Use Speech Recognition***: enable recognition of your own voice to do speech to text when chatting
   - ***Use Saved Config*** (deprecated): use previous settings directly (click `No` if it is the first time you open the exe or if you changed something in your inputs, else it will load your previous settings and ignore your changes)
   - ***Voice Sample(Tortoise)***: reference samples for Tortoise
   - ***Voice Sample (YourTTS)***: reference voice for YourTTS
- Be sure to click every button with the option you want and fill in everything
- Submit and play (no need to launch DDLC yourself)! 

<img src="https://github.com/Rubiksman78/MonikA.I/blob/main/images/updated_gui.png" width=35% height=35%>

⚠️ **WARNING** ⚠️: If the terminal opened when you launched the `main.exe` closes just after you submit, it is not working! To see the issue, launch the `main.exe` from your Command Prompt or Powershell (<kbd>Shift</kbd>+<kbd>Right Click</kbd> -> Open in terminal -> Write `main.exe` -> <kbd>Enter</kbd>)

# Action control feature

If you want or don't want to use the feature where Monika can control actions directly, be sure to check the option on the login screen and **also** the option in Submod settings directly in MAS.

<img src="https://github.com/Rubiksman78/MonikA.I/blob/main/images/ingame_options.png" width=20% height=20%>

# Full voicing mode

- Do the same steps 
- Instead of launching `main.exe`, launch `voice.exe`
<img src="https://github.com/Rubiksman78/MonikA.I/blob/main/images/voicing.png" width=50% height=50%>

- Wait for the message `Waiting for connection...` to appear and launch DDLC *yourself* (important)

# Common notes
Your antivirus might block the execution of the file but it is a common issue with `pyinstaller` to convert python files to executables. All the code is available here for transparency.