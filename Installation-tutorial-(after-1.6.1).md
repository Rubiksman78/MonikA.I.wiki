# Installing the mod

- Install `git` for your OS: https://git-scm.com/downloads
- Go to the Github project: https://github.com/Rubiksman78/MonikA.I
- Go to `Releases` and download:
   - `Monik.A.I-game-version.zip`
   - `Monik.A.I-version.zip` from the Drive link
- Unzip `MonikA.I-game-version.zip` and put it in your DDLC folder, at the same level as the existing game (they have to merge together)
<img src="https://cdn.discordapp.com/attachments/1063968734831706217/1063969077086916618/tuto3.png" width=50% height=50%>

## Setup the main script

- Unzip `Monik.A.I-version.zip` at the location you want (avoid putting it in your DDLC folder)
- Double click `setup_gpu.bat` if you have a GPU setup with Nvidia,CUDA,cudNN and want to use it for faster execution (Reminder: Be sure to have setup the Nvidia Drivers, **CUDA 11.7** (download the 11.7 version and not another one) and the corresponding cudNN (tutorial [here](https://medium.com/geekculture/install-cuda-and-cudnn-on-windows-linux-52d1501a8805)) )
- Download the Tortoise TTS models on this [drive](https://drive.google.com/file/d/1yAoG1cl5gEwa1thcTi-Mwma5AIaWCQxN/view?usp=sharing) if you want to use it and put the two folders inside the zip in your folder `C:/Users/YourName/.cache/`
- Double click `run.bat` that will call automatically `main.py` and begin to play (same for `voice.bat` that will call `voicing.py`)
- If you want to customize the voice for Tortoise-TTS, it will be in `tortoise-tts-fast/tortoise/voices` (see the README for more details, there are samples in `example_samples`, you can move this folder in the previous folder)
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
   - ***Pygmalion model***: which model size you want to use for pygmalion chatbot (see this [page](https://github.com/Rubiksman78/MonikA.I/wiki/Install-Pygmalion-locally) for more details about what size is appropriate for you), read next section to add models correctly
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
- Double click `update.bat` if there is a new version announced, you won't need to download the zip again thanks to this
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