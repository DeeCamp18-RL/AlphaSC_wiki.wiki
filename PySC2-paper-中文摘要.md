StarCraft II: A New Challenge for Reinforcement Learning
========================================================

## Reward Structure
定义两种reward structure：
* 三元reward：1 (win) / 0 (tie) / -1 (loss)  
在一场游戏结束后获得，是我们实际真正在意的reward
* 暴雪reward  
在结算界面看到的各项分数，我们在每一个step都提供这一reward，
因此可以用于RL算法的reward计算。
暴雪reward仅根据以下项目计算
    * 当前资源
    * 已升级的科研
    * 单位和当前存活/建造中的建筑
暴雪reward远远没有三元reward那么稀疏，且确实与胜败有一定程度的关联。

## Observation
SC2的API并不会如游戏本体那样生成RGB像素画面，
而是产生一系列特征层，
这些特征层将人类从RGB画面中获得的信息抽象出来，
同时保留了核心的空间和画面概念。

因此，主要的observation为这一系列的特征层，
其中有一部分为标量(scalar，例如hp，height)，而另一部分为分类(categorical，例如单位id，可见度)。

诸如矿和气的储量，建造队列以及载具中装载的单位也作为信息提供。

音频信息（如：“矿物储量不足”）并没有提供但重要的提示信息仍然会作为observation的一部分提供出来。

与游戏中的斜下投影观察不同，特征层采用垂直向下的投影观察以简化observation。
因此，无论单位在screen的任何位置，它们的大小都是一样的，
（在正常游戏界面中，位于屏幕上方的单位会比下方的更小）
但这会导致特征层的表示和人实际在游戏中看到的不完全匹配。
相比玩家的梯形视角区域，agent观察到的是正方形区域，
因此agent在前景(front，即靠近camera区域，或说屏幕下方)，看到的比玩家略多，
而在背景(back)，看到的比玩家略少。
这意味着人类在replay中做的某些操作不能完整地被表示。

## Action
游戏中有很多复合操作，如移动一个单位，玩家需要先单击选中它然后再在想要移动到的位置单击，
相较要求agent产生这三个按键/鼠标操作，我们提供了原子操作版本：move_screen(queued, screen)。

在游戏中，并非所有action都在任何时候可选，例如move操作仅在选中了单位时有效。
我们在每个step提供了可用action列表给agent供其选择，选择不可用的action被当作错误，
因此agent应当筛选它们的action以保证只进行合法的操作。

我们相信在这样的设计下，PySC2相比旧有的框架的优势在于：
* 从人类对战的replay中学习变得更简单
* 不再要求agent对每个unit下达单独的指令，一定程度上减少了超人类APM的产生
* The game was designed to be played with this UI, and the balance between strategic high
level decisions, managing your economy, and controlling the army makes the game more
interesting.

## Mini-Games Task
见wiki页面[mini games](https://github.com/DeeCamp18-RL/AlphaSC_wiki/wiki/PySC2-mini-games-%E7%AE%80%E4%BB%8B)

## Raw API
SC2也有类似Brood API的raw API，其中observation是一列表的地图上所有可见单位以及它们的属性（单位类别，所有者，坐标，hp等等），但不包括任何视觉成分。战争迷雾仍然存在，但由于没有camera，所以你可以同时看到所有可见单位。这是一个更简单也更精确的表达，但并不match人类从游戏中获取信息的方法。因此使用raw API如同作弊，因为它提供了太多额外信息。

使用raw api，动作通过unit identifier直接控制单位或者group，没有选择单位这一操作的必要，这使得agent可以有超过人类的控制接口所允许的精度，因此可以实现超人类的行为。

尽管我们没有使用任何来自raw api的信息来训练我们的agent，它们还是在我们发行的包中被保留，以支持特殊需求。

