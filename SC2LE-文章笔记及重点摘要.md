# SC2LE : StarCraft II Learning Environment

## 摘要

本文介绍了SC2LE，一种基于星际争霸2的强化学习环境。该问题挑战在于：

- 这是一种由多玩家分别控制多个agent的交互环境
- 这是一种只能观察地图局部的、信息不完备的游戏
- 由于有成百上千的可交互单位，有巨大的Action空间
- State空间巨大
- 一个行为可能会延迟到上千步以后才能得到回报

## Introduction

SC2LE为探索强化学习的前沿提供了独一无二的机会：

- 这是一种多玩家分别控制多agent，在竞争中获取资源和影响力的游戏
- 每名玩家需要控制大量需要协作的单位，以达到共同的目标：获胜
- 这是一种信息不完备的游戏，仅能借助可移动的local camera获取游戏信息或与单位进行交互。甚至需要控制单位去探索地图与对手的状态
- 存在“战争迷雾”，对游戏状态的观察进一步受限
- Action空间十分巨大，约<img src="https://latex.codecogs.com/gif.latex?10^{8}" title="10^{8}"/>种可能的操作组合。
- 许多类别的单位和建筑有着独特的可选action，随着选中单位和游戏进程的变化而变化
- 一场游戏持续时间长，包含大量操作。游戏早期行为的效果可能在游戏后期才显现出来，对选择action的时序提出了巨大挑战

SC2LE提供的是一种与人类视角接近的观察界面，而不是程序化数据接口

## 相关工作

计算机游戏为评估各种人工智能算法提供了一种标准方法，这些游戏大多具有如下特征：

- 有清晰的获胜标准和度量
- 计算机游戏通常输出包含大量数据的数据流，对深度网络友好
- 这些游戏由外部（游戏制作方）针对人类进行设计，同时兼顾趣味性和挑战性。这确保算法研究人员无法调整游戏难度，使问题变得更简单。
- 游戏可在任意场合运行在同一套接口下，使得不同研究人员之间可以共享进展与困境。
- 某些场景下存在一些狂热的人类玩家，这使得利用高水平人员评估算法表现成为可能。
- 游戏运行在虚拟场景下，可由外部控制调整游戏速度（加快训练进程）

## SC2LE环境

![sc2le](https://github.com/DeeCamp18-RL/AlphaSC_wiki/blob/master/wiki_images/SC2LE_1.png)

- [StarCraft II API](https://github.com/Blizzard/s2client-proto)允许程序控制游戏
- Windows 与 Mac OS环境可运行完整游戏 + API
- Linux下提供headless版无界面游戏，适合服务器无GUI运行
- [PySC2](https://github.com/deepmind/pysc2)是基于SC2LE构建的Python接口，为RL进行优化，开源
- 游戏画面每秒更新16次(16 fps，普通模式）或22.4次（22.4 fps，快速模式）
- PySC2中包含了7个[mini games](https://github.com/DeeCamp18-RL/AlphaSC_wiki/wiki/PySC2-mini-games-%E7%AE%80%E4%BB%8B)
- 游戏大部分是确定性的，随机因素主要源自美观原因：武器速度和更新顺序。可通过设置固定的随机种子来降低这些随机性

### 游戏环境总览 + reward结构
