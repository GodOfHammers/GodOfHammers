# Srikanth Polisetty

I'm a computing graduate of the Australian National University, based in Canberra. I work on applied machine learning and computer vision. My current focus is evaluating AI agents that operate desktop software.

## Agentic AI: testing what actually happened

I asked a desktop agent to calculate **24 × 17** in Windows Calculator. The agent reported **408**. Calculator still showed **0**. The arithmetic was right; the task hadn't passed.

My acceptance test is about the application, not the chat reply: identify the intended window, check that it received the input, then read the result back from that same window. If focus changes or the result can't be confirmed, the outcome stays unknown, not successful.

I'm exploring how to keep those checks independent of the model that proposes an action. The next test is whether the agent can stop or recover when a different window takes focus. Passing a scripted test alone doesn't establish that it works in unfamiliar apps.

## Public ML projects

- **[Transformer reproduction in PyTorch](https://github.com/GodOfHammers/attention-is-all-you-need)**: an English–German translation model with training and decoding scripts, unit tests and evaluation notes.
- **[PlantDis](https://github.com/GodOfHammers/plantdis)**: an ANU team project for plant-disease detection. I worked on TensorFlow Lite inference in Flutter, including parsing model outputs and repairing browser camera capture.

**Tools:** Python, PyTorch, Flutter, JavaScript, Node.js and SQL.

[LinkedIn](https://au.linkedin.com/in/srikanthp12)
