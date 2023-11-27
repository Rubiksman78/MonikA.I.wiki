(Refer to this [page](https://github.com/Rubiksman78/MonikA.I/wiki/Install-Local-Chatbots-locally/52bd002e54f749a9f15a8264e0bbdb594cb3e84b) before 2.0 update)

# How to add chatbots models

- Follow the instructions of [text-generation-webui](https://github.com/oobabooga/text-generation-webui) to download the repository and launch `start_linux.sh`, `start_windows.bat`, `start_macos.sh`, or `start_wsl.bat` as indicated.
- On Huggingface website go to the model page, for example `https://huggingface.co/PygmalionAI/pygmalion-2.7b`
<img src="https://github.com/Rubiksman78/MonikA.I/blob/main/images/new_version_5.png" width=50% height=50%>

- Note the name of the model, for instance `PygmalionAI/pygmalion-2.7b`
- In the `text-generation-webui` window (available after the launch of the `start` file at the local URL), load the model in the Model tab by writing the precedent name of the model in the Download model section.
<img src="https://github.com/Rubiksman78/MonikA.I/blob/main/images/webui.png" width=70% height=70%>

- Once the model downloaded, click on Model at the top left and select the model.
- Several options are made available in [text-generation-webui](https://github.com/oobabooga/text-generation-webui), just be sure to select `use_fast` if the model you've chosen doesn't have a proper tokenizer which would return an error. Then click load.
- You can customize the character used for the conversation by putting a proper example in the folder `characters` of `text-generation-webui`. An example for Monika is available in the Monik.A.I folder named `monika.yaml` that you can put in the said folder and then select in the `text-generation-webui` window.