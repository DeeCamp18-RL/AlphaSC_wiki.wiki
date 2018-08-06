从这篇wiki可以跳转到绝大部分其它wiki文章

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

SC2中最典型的对战是 1T v 1T的对战模式，当然组队对战(2v2, 3v3, 4v4)和多于2组的对战(1v1v1...)也是被支持的。

为了获得胜利，玩家必须：

1. 收集资源（水晶和气矿）
2. 建造用于生产的建筑物
3. 积累军队
4. 消灭对手的所有建筑

SC2内置的AI是基于手工定义的规则，并内置了10种难度等级（最强的3个等级有采集资源加成或视野特权）

虽然手工定义的策略导致内置AI的玩法单一，人类很快就会失去兴趣。但作为baseline，为训练RL AI提供了机会

SC2LE定义了两种reward：

1. 稀疏的三元组，1(win) / 0(tie) / -1(loss)，在一局游戏结束后才能获得回报，在游戏进行过程中回报一直是0
2. 暴雪分数，每一个step都会更新，只取决于当前积累的资源数量、达到的科技水平、完成或正在建造的建筑物及部队

这意味着玩家采集资源会获得更多的暴雪分数，而损失建筑物和部队会降低分数。同时其它所有的<b>行为</b>（如建造建筑物、训练部队，研究科技）本身不会影响分数。

note: paper在这里没有详细说明，我的理解是影响分数的因素是当前状态，而不是某个行为。这样的reward可以避免AI不断执行“建造-取消”的循环来刷分。

### 观察量 observations

SC2的游戏界面是3D渲染的，但SC2 API并不渲染RGB图像，而是生成一组"特征图层"(feature layers)

这与平时看到的游戏画面有些不同，但保留了游戏核心的空间和图像信息。

特征图的分辨率 N, M >= 64，过小会导致无法选中小单位，如虫族的小狗

![sc2le-2](https://github.com/DeeCamp18-RL/AlphaSC_wiki/blob/master/wiki_images/SC2LE_2.png)

特征图层分为两类：

- minimap，相当于游戏界面左下角的小地图
- screen，local camera在当前位置获取的、呈现在游戏主界面上的各种图像
- 此外，还有一些非空间信息，如资源数量、当前可用的action集合、选中的单位id、建造队列、当前运载单位中包含的部队列表等

在未来，可能会探索基于RGB信息训练AI，但目前这还是一项非常有挑战的研究

参考资料：

- [PySC2 observation](https://github.com/DeeCamp18-RL/AlphaSC_wiki/wiki/PySC2-observation-%E6%96%87%E6%A1%A3)
- [PySC2 screen features](https://github.com/DeeCamp18-RL/AlphaSC_wiki/wiki/PySC2-sceen_features-%E6%96%87%E6%A1%A3)


### 行为 Actions

- SC2 API将一些常用动作封装为原子操作

  一些确实需要多个连续操作的行为，以队列的形式传入一个原子操作中

  例如将选中单位跨越地图移动，则需要“选中单位并按m”，“按住shift“，“点击目标点”三个操作
  
  这些操作作为队列传入move_screen中

- 有一些action要求带有参数，例如move_screen( queued, screen )
- 另外一些action则无参数
- 如果执行了当前不可用的action，则会被认为是错误
- API每8帧与agent进行一次交互，这将agent的APM限制到了约180左右
- 并没有super human的API，例如分别控制每一个单位。（即不能直接给unit id来分别控制，需要像人类一样点选）

详见：

[PySC2 actions 文档](https://github.com/DeeCamp18-RL/AlphaSC_wiki/wiki/PySC2-actions-%E6%96%87%E6%A1%A3)

[Action List](https://github.com/DeeCamp18-RL/AlphaSC_wiki/blob/master/pysc2-1.2-docs/Action_List.txt)

[env.md](https://github.com/DeeCamp18-RL/AlphaSC_wiki/blob/master/pysc2-1.2-docs/environment.md)

### mini games描述

所有的mini games都以.SC2Map文件的形式存在，按照游戏地图的方式加载即可

详见：[mini games](https://github.com/DeeCamp18-RL/AlphaSC_wiki/wiki/PySC2-mini-games-%E7%AE%80%E4%BB%8B)

### Raw API

详见：[pysc2 raw api](https://github.com/DeeCamp18-RL/AlphaSC_wiki/wiki/PySC2-paper-%E4%B8%AD%E6%96%87%E6%91%98%E8%A6%81#raw-api)

> SC2也有类似Brood API的raw API，其中observation是一列表的地图上所有可见单位以及它们的属性（单位类别，所有者，坐标，hp等等），但不包括任何视觉成分。战争迷雾仍然存在，但由于没有camera，所以你可以同时看到所有可见单位。这是一个更简单也更精确的表达，但并不match人类从游戏中获取信息的方法。因此使用raw API如同作弊，因为它提供了太多额外信息。

> 使用raw api，动作通过unit identifier直接控制单位或者group，没有选择单位这一操作的必要，这使得agent可以有超过人类的控制接口所允许的精度，因此可以实现超人类的行为。

> 尽管我们没有使用任何来自raw api的信息来训练我们的agent，它们还是在我们发行的包中被保留，以支持特殊需求。

## 强化学习：Baseline Agents

### 学习算法（略）

- RL
- Asynchronous Advantage Actor Critic(A3C) [[arxiv]](https://arxiv.org/abs/1602.01783)
- Policy based method

由于action空间实际上是一个层叠的结构，每一个action（例如移动目标）实际上都是一系列的操作。

如果直接讲这个层叠结构展开，即使输入的是低分辨率的特征图层，模型参数量也将达到上百万。因此这里我们使用"auto-regressive"的方法和chain rule来表述policy：

<img src="https://latex.codecogs.com/gif.latex?\pi&space;(a|s)=\prod_{l=0}^L&space;\pi&space;(a^{l}&space;|&space;a^{<l},&space;s)" title="\pi (a|s)=\prod_{l=0}^L \pi (a^{l} | a^{<l}, s)" />

### Agent模型结构
![sc2le-3](https://github.com/DeeCamp18-RL/AlphaSC_wiki/blob/master/wiki_images/SC2LE_3.png)

#### Atari-net Agent

- 特征图层经过两层卷积，参数分别为(filters=16, size=8, stride=4)和(filters=32, size=4, stride=2)
- 激活函数ReLU

#### FullyConv Agent

- 为了保留更多的空间信息
- Conv2D(16, size=5, no stride) + Conv2D(32, size=3, no stride)
- 非空间信息以广播（broadcast）的形式与卷积结果融合
- 非空间全连接层节点数256，activation=ReLU
- 空间信息由一个1x1卷积生成

#### FullyConv LSTM Agent

- 带有记忆功能的Agent

#### Random agents

- Random policy，从所有可用的action中随机选择一个。它证明了action空间的巨大及输出合理action的难度
- Random search 随机初始化一批policy networks，评估20个episodes，保留分值最高的那个network

#### Results

![sc2le-4](https://github.com/DeeCamp18-RL/AlphaSC_wiki/blob/master/wiki_images/SC2LE_4.png)

- RL AI与游戏内置AI对战得到的结果，Full game
- 使用A3C算法，预估步数K=40，优化器=RMSProp，学习率介于<img src="https://latex.codecogs.com/gif.latex?(10^{-5},&space;10^{-3})" title="(10^{-5}, 10^{-3})" />，并带有线性退火
- 不令人意外的是，RL AI基本上打不过内置AI。但这三个agent中，反而是无记忆的FullyConv的表现相对较好
- mini games的表现，图略

## Replays监督学习（欢迎勘误）

- 得益于战网天梯，暴雪有上百万局对战回放Replays
- 原论文中有一些对人类操作的分析和统计数据
- 监督学习这里，使用的都是不带记忆的网络结构
- 将对战replays录像拆分为若干帧，使用每一幅画面训练模型，画面之间没有关联
- 由于平局非常少（在所有对战中占比不到1%），设置预测结果为二分类，1=win, 0=loss or tie

### value predictions

![sc2le-5](https://github.com/DeeCamp18-RL/AlphaSC_wiki/blob/master/wiki_images/SC2LE_5.png)

- 由于reward被划分为2类，实际上就是通过观察游戏画面，给出胜率预测

### policy predictions

![sc2le-6](https://github.com/DeeCamp18-RL/AlphaSC_wiki/blob/master/wiki_images/SC2LE_6.png)


- 预测的是当前状态下，玩家会执行什么action
- 使用一个mask过滤当前不可用的action

## 总结

略