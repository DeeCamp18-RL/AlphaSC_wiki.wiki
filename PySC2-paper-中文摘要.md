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