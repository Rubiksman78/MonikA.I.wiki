# Installing the mod

- Install `git` for your OS: https://git-scm.com/downloads
- Go to the Github project: https://github.com/Rubiksman78/MonikA.I
- Go to `Releases` and download:
   - `MonikA.I-game-version.zip`
- Unzip `MonikA.I-game-version.zip` and put it in your DDLC folder, at the same level as the existing game (they have to merge together)
<img src="https://cdn.discordapp.com/attachments/1063968734831706217/1063969077086916618/tuto3.png" width=50% height=50%>

## Setup the python files

- Install Python 3.8.10 from the official website: https://www.python.org/ftp/python/3.8.10/python-3.8.10-amd64.exe (be sure to click Add to Path when launching the installer)
<img src="https://github.com/Rubiksman78/MonikA.I/blob/main/images/new_version_4.png" width=40% height=40%>

- If you don't have Visual Studio C++ setup, follow this [tutorial](https://stackoverflow.com/questions/64261546/how-to-solve-error-microsoft-visual-c-14-0-or-greater-is-required-when-inst), it is mandatory for having TTS well built.
- On the folder where you want to install the project (not necessarily and not advised in your DDLC folder), open a Command Prompt or Powershell and run this command `git clone https://github.com/Rubiksman78/MonikA.I.git`

- Be sure to have only the Python3.8 version on your PC or modify your `setup.bat` line 2 `py -m venv venv` by `py -3.8 -m venv venv` if it isn't done already
- Double click `setup_cpu.bat` or `setup_gpu.bat`(need to have GPU,CUDA and cudNN setup) to install all the requirements and the TTS folders.
- If the last command `cp bitsanbytes` doesn't work, do it manually by copying the folder `bitsandbytes` and putting it in `venv/Lib/site-packages`, select "Overwrite existing files" if it is asked by your system.
- If you want to customize the voice for Tortoise-TTS, it will be in `tortoise-tts-fast/tortoise/voices` (see the README for more details, there are samples in `example_samples`)
- Double click `run.bat` to launch the main and follow the incoming instructions.
<img src="https://github.com/Rubiksman78/MonikA.I/blob/main/images/new_version_2.png" width=30% height=30%>
<img src="https://github.com/Rubiksman78/MonikA.I/blob/main/images/new_version_3.png" width=35% height=35%>

# Explanation of the inputs:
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
- Submit and play (no need to launch DDLC yourself if you didn't use `Launch Yourself`)! 

<img src="https://github.com/Rubiksman78/MonikA.I/blob/main/images/updated_gui.png" width=35% height=35%>

# Update new versions

To update to versions coming after 1.6.1, you'll just have to:
- Run `git pull` in the project folder to update python scripts 
- To update if there are new modules, run `update.bat`
- Download the latest `Monik.A.I-game-version.zip` in `Releases` or use the Auto Updater directly in MAS.

# How to add new Pygmalion and other chatbot models now

- On Huggingface website go to the model page, for example `https://huggingface.co/PygmalionAI/pygmalion-2.7b`
<img src="https://github.com/Rubiksman78/MonikA.I/blob/main/images/new_version_5.png" width=50% height=50%>

- Follow the instructions to download the model like this on your Command Prompt or Powershell opened wherever you want:
```
git lfs install
git clone https://huggingface.co/PygmalionAI/pygmalion-2.7b
```
- Once the download is finished, put the folder created in `chatbot_models` in the Monik.A.I folder. You will be able to choose it in your next login !

# Action control feature

If you want or don't want to use the feature where Monika can control actions directly, be sure to check the option on the login screen and **also** the option in Submod settings directly in MAS.

<img src="https://github.com/Rubiksman78/MonikA.I/blob/main/images/ingame_options.png" width=20% height=20%>

# Common notes
Your antivirus might block the execution of the file but it is a common issue with python files. All the code is available here for transparency.