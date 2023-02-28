# Hardware specifications and setup

To use Pygmalion AI models running locally, be sure to have a GPU. There are several models with different sizes:
- 350m and 1.3b can fit in little GPUs (< 4GB of VRAM)
- 2.7b can fit with around 6-8GB VRAM
- 6b need at least 10GB VRAM

Normally it would require +16GB of VRAM but with int8 quantization and offloading on CPU, it can fit on such GPUs.

Be sure to have setup the Nvidia Drivers, **CUDA 11.7** (download the 11.7 version and not another one) and the corresponding cudNN (tutorial [here](https://medium.com/geekculture/install-cuda-and-cudnn-on-windows-linux-52d1501a8805)) and some storage space available (6GB for the 2.7B and 15GB for the 6B model).

Int8 quantization also need specific GPUs NVIDIA only: NVIDIA Turing (RTX 20xx; T4) or Ampere GPU (RTX 30xx; A4-A100); (a GPU from 2018 or older).

# Parameters for inference

As the model is open-sourced by Pygmalion AI, you can customize a lot of things for the generation. You can change multiple parameters for inference in `pygmalion/pygmalion_config.yml`:
- `max_new_tokens`: amount of tokens generated without counting the user input (see a token like a word)
- `temperature`: control the randomness of the model, lower values for more deterministic but more in character answers, bigger values for more "creativity" (between 0.5-1 is good)
- `repetition_penalty`: penalize the model for repeting same sentences or words (1.0-1.3)
- `use_int_8`: enable int8 quantization to make the model lighter in GPU RAM. Set if to `false` if your GPU is a little too old for that
- You can try to modify the other parameters but the previous one are the easiest to understand

You can see the chat history in `chat_history.txt` which is directly load each time you launch the game to make the model remember your previous conversation.

More information on their official rentry [here](https://rentry.org/pygmalion-ai#pygmalion-guide-and-faq).

# How to add models in my folder?

Please refer to this [part](https://github.com/Rubiksman78/MonikA.I/wiki/Installation-tutorial-(after-1.6.1)#how-to-add-new-pygmalion-and-other-chatbot-models-now) of the other page.