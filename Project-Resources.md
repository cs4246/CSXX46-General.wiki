## For project types 1-2 (exposition and application), some good sources of references include:

* Your "AI: A Morden Approach" textbook.
* Association for the Advancement of Artificial Intelligence (AAAI) website: <https://aaai.org/>
* International Conference on Automated Planning and Scheduling website: <http://www.icaps-conference.org>
* Online lectures on AI in Video games, Drug Discovery, AI for good
* Online proceedings of the premier AI conferences and workshops
* Rule-Based Expert System Shell: <https://www.clipsrules.net>
* On Reinforcement Learning:
    1. A list of key papers in reinforcement learning: <https://spinningup.openai.com/en/latest/spinningup/keypapers.html>
    2. OpenAI Gym environments: <https://gymnasium.farama.org/> 
    3. pysc2: an interface of StarCraft II mini-games environment: <https://github.com/deepmind/pysc2>
    4. MineRL: an interface and replay database of MineCraft game environment: <https://minerl.io/basalt/>

## For project type 3 (competition), some relevant competitions include:

* ICAPS Planning competition <http://ipc.icaps-conference.org/> 
* Lux AI challenge <https://www.lux-ai.org/>
* `>_Terminal` game challenge <https://terminal.c1games.com/> 
* AWS Deepracer competition <https://aws.amazon.com/deepracer/>
* More links: 
    1. <https://www.gocoder.one/blog/ai-game-competitions-list>
    2. <https://www.aicrowd.com/>
    3. <https://2023.ieee-cog.org/competitions/>

## Datasets

These are some of the datasets which you can use to get started with your problem statement. However, feel free to find other resources or create your own datasets.

* [Kaggle](https://www.kaggle.com/datasets?search=social+good) - these datasets are specifically for the tag “social good”.
* [Natural language processing datasets](https://nlpprogress.com/): links to many NLP problems and their datasets.
* [OpenAI Gym](https://www.gymlibrary.dev/): toolkit for developing and comparing reinforcement learning algorithms.
* [LTA Datamall](https://datamall.lta.gov.sg/content/datamall/en.html): contains static and dynamic datasets for Singapore’s vehicular traffic.
* [OpenStreetMaps](https://www.openstreetmap.org/): contains network information for geospatial data.
* [Reddit](https://www.reddit.com/r/datasets/): Reddit datasets 
* [Google Public Datasets](https://www.google.com/publicdata/directory)  
* [European Union Open Data Portal](https://data.europa.eu/euodp/en/data/) 
* [US Healthcare Data](https://healthdata.gov/)

## Planners

* [AIPlan4EU](https://www.aiplan4eu-project.eu/): A toolkit to build powerful and various planners.
* [PANDA](https://www.uni-ulm.de/en/in/institute-of-artificial-intelligence/research/software/panda/): a project to plan and act in network decomposition architectures, e.g., hierarchical planning.

## Libraries

* [PyTorch](https://pytorch.org/): open-source deep learning framework.
* [HuggingFace](https://huggingface.co/docs/transformers/index): Package containing pretrained transformer-based models for different AI tasks.
* Explainable AI [IBM](https://github.com/Trusted-AI/AIX360), [MSFT](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-machine-learning-interpretability-aml): Package for implementing various explainable ai methods.
* [NetworkX](https://networkx.org/): python package for manipulating graphs.
* [OSMnx](https://osmnx.readthedocs.io/en/stable/): Python package that lets you download geospatial data from OpenStreetMap and model, project, visualize, and analyse real-world street networks
* [Natural language Toolkit (NLTK)](http://nltk.org/): a set of tools for basic NLP (Natural Language Processing) in Python
* [OpenCV](https://opencv.org/): Python libraries for simple computer vision
* [BeautifulSoup](https://www.crummy.com/software/BeautifulSoup/bs4/doc/), [Scrapy](https://scrapy.org/), [Scrapera](https://github.com/DarshanDeshpande/Scrapera): Python web scrappers to create your own datasets.
* [Pandas](https://pandas.pydata.org/), [NumPy](https://numpy.org/), [GeoPandas](https://geopandas.org/en/stable/) (Pandas for geospatial data): data science packages.
* [CausalInference](https://causalinferenceinpython.org/): package that implements various statistical methods for inference.


## Appendix: AI Planning and Decision Making Competitions  

These resources support hands-on work in automated planning, scheduling, sequential decision making, multi-agent coordination, reinforcement learning, and adaptive agents. They complement standard machine-learning projects by emphasising long-horizon decisions, coordination, uncertainty, and adaptation. 

(Links and status verified 21 August 2026.) Competition schedules change, please consult the official pages. Completed competitions are included only where their environments, starter kits, benchmarks, or results remain useful for projects. 

---

### 1. Recent and Recurring Competitions

| Competition                          | Focus                                          | Why It’s Relevant                           | Link |
|--------------------------------------|-----------------------------------------------|---------------------------------------------|------|
| **International Planning Competition – IPC 2026** | Automated planning; the 2026 edition included numeric planning (Optimal, Satisficing, and Agile tracks) and the first Epistemic Planning track | Flagship benchmark competition for automated planning, spanning formal planning and reasoning about beliefs and knowledge in multi-agent settings | 2026 edition completed; [Numeric Planning tracks](https://ipc2026-numeric.github.io/) and [Epistemic Planning track](https://sites.google.com/view/epistemic-competition) |
| **Automated Negotiating Agents Competition – ANAC 2026**                 | Automated negotiation, bidding and acceptance strategies, opponent modelling, supply-chain negotiation, and human-agent negotiation | Directly applies decision theory and multi-agent strategy to autonomous agents | Recurring competition; 2026 edition completed; [official site](https://anac.cs.brown.edu/anac) ([ANAC Live Competition](https://anac.cs.brown.edu/anac)) |
| **Flatland ECML 2026 Challenge** | Multi-agent railway rescheduling, routing, coordination, intermediate stops, and time windows  | Supports planning, search, optimisation, operations research, and RL in a dynamic transport setting | 2026 edition completed; [official site](https://flatland-association.github.io/flatland-book/challenges/ecml2026.html) ([Flatland Association](https://flatland-association.github.io/flatland-book/challenges/ecml2026.html)) |
| **RoboCup Rescue Simulation League**            | Disaster simulation and intelligent agents for search, rescue, coordination, and resource allocation | A long-running setting for multi-agent planning and decision making under uncertainty | Recurring RoboCup league; [official site](https://rescuesim.robocup.org/) ([RoboCup 2026](https://2026.robocup.org/leagues/robocuprescue/)) |
| **League of Robot Runners 2026**            | Task assignment, lifelong multi-agent path finding, execution control, and stochastic delays | Integrates scheduling, path planning, coordination, and robust execution in warehouse-scale scenarios | 2026 main round completed; [official site](https://www.leagueofrobotrunners.org/) ([League of Robot Runners](https://www.leagueofrobotrunners.org/)) |
| **NS-Gym AAMAS 2026 Non-Stationarity Challenge** | Decision agents that detect, adapt to, and recover from environmental changes | Supports RL, online planning, meta-learning, and continual learning under non-stationarity | 2026 competition completed; framework remains reusable; [official site](https://nsgym.io/aamas2026_competition.html) ([NS-Gym](https://nsgym.io/aamas2026_competition.html?utm_source=chatgpt.com)) |


---

### 2.  Archived Competitions with Reusable Environments

| Resource                          | Focus and Use                                          |  Status and Link |
|--------------------------------------|-----------------------------------------------|------|
| **Multi-Agent Programming Contest / MASSim**               | Cooperative agents with limited local information, coordinated task completion, multi-agent programming, and norm-sensitive scenarios | Last competition held in 2022; no confirmed next date; [official site](https://multiagentcontest.org/) ([Multi-Agent Programming Contest](https://multiagentcontest.org/)) |
| **MineRL / BASALT**     | Minecraft-based sequential decision making, sample-efficient RL, imitation learning, human feedback, and tasks without predefined reward functions | Last BASALT competition held at NeurIPS 2022; [MineRL repository](https://github.com/minerllabs/minerl) ([Proceedings of Machine Learning Research](https://proceedings.mlr.press/v220/milani23a.html)) |
| **Lux AI Challenge – Season 3** | Multi-agent 1v1 strategy-game agents using programmed policies, imitation learning, RL, or meta-learning  | Closed on 24 March 2025; environment and submissions remain useful for projects; [Kaggle page](https://www.kaggle.com/competitions/lux-ai-season-3) ([Kaggle](https://www.kaggle.com/competitions/lux-ai-season-3)) |

---

### 3. Benchmark Environments — Not Competitions  

| Environment                          | Focus                                          | Why It Is Relevant                           | Link |
|--------------------------------------|-----------------------------------------------|---------------------------------------------|------|
| **MiniGrid**        | Configurable grid worlds involving navigation, objects, keys, doors, mazes, and hierarchical missions      | Lightweight environment for planning, RL, curriculum learning, and grounded instruction following | [Official documentation](https://minigrid.farama.org/)([GitHub](https://github.com/Farama-Foundation/MiniGrid)) |
| **PettingZoo**        | Cooperative, competitive, turn-based, and simultaneous-action multi-agent environments      | Maintained standard API and reference environments for multi-agent RL and sequential decision making | [Official documentation](https://pettingzoo.farama.org/)([PettingZoo](https://pettingzoo.farama.org/)) |

### Useful Competition Portals 
For new competition cycles, use the following official discovery pages rather than generic conference homepages: 
* [ICAPS Competition Archive](https://www.icaps-conference.org/competitions/) for automated planning and scheduling competitions. ([ICAPS](https://www.icaps-conference.org/competitions/)) 
* [AAMAS 2026 Competitions](https://cyprusconferences.org/aamas2026/competitions/) for multi-agent planning, routing, adaptation, games, and coordination challenges. ([Cyprus Conferences](https://cyprusconferences.org/aamas2026/competitions/)) 
* [NeurIPS 2026 Competitions](https://blog.neurips.cc/2026/07/28/neurips-2026-competitions-announced/) for the latest accepted machine-learning, agent, robotics, optimisation, and evaluation competitions. Sixteen competitions were announced on 28 July 2026; participation schedules vary by competition. ([blog.neurips.cc](https://blog.neurips.cc/2026/07/28/neurips-2026-competitions-announced/))

---


## Miscellaneous

* [Probabilistic Graphical Models](http://www.cs.cmu.edu/~epxing/Class/10708-14/lecture.html): PGM lectures conducted in CMU by Prof Eric Xing.
* [PythonRobotics](https://github.com/AtsushiSakai/PythonRobotics): A useful python libraries for robotics.
* [Explainable AI (XAI) papers:](https://arxiv.org/search/cs?query=explainable+ai&searchtype=all&abstracts=show&order=-announced_date_first&size=50) arXiv links for papers on explainable AI
* [Collection of all explainable AI resources](https://github.com/wangyongjie-ntu/Awesome-explainable-AI)
* [Blog](https://library.famu.edu/c.php?g=577356&p=3982811) on how to conduct literature review.
* For SoC accounts and clusters:
    - How to register for SoC account: <https://mysoc.nus.edu.sg/~newacct>
    - How to apply/activate SoC computing clusters: <https://mysoc.nus.edu.sg/~myacct/services.cgi>
    - SoC computing clusters using guide: <https://dochub.comp.nus.edu.sg/cf/guides/compute-cluster/start>
    - How to setup SoC VPN: <https://dochub.comp.nus.edu.sg/cf/guides/network/vpn>