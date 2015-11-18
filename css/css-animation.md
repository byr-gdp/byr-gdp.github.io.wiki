# animation

## syntax

1. 指定动画一个周期持续的时间，以及动画效果的名称

	`animation: 1s rainbow`，`rainbow`对应指定的`@keyframes`

2. 加入**infinite**关键字，可以让动画无限次播放。

	`animation: 1s rainbow infinite`

	也可以将**infinite**改为需要执行的次数

3. `animation-fill-mode`设置结束状态

	取值如下

	1. forwards: 最后一帧
	2. backwards: 第一帧(无效)
	3. none: 默认值（动画未开始前）
	4. both: 轮流应用forwards和backwards
	
4. `animation-direction`设置方向

	取值如下

	1. normal
	2. reverse
	3. alternate
	4. alternate-reverse	

	
5. 单个属性

	0. `animation: 1s 1s rainbow linear 3 forwards normal;`
	1. `animation-name: rainbow;`
	2. `animation-duration: 1s;`
	3. `animation-timing-function: linear;`
	4. `animation-delay: 1s;`
	5. `animation-fill-mode:forwards;`
	6. `animation-direction: normal;`
	7. `animation-iteration-count: 3;`

6. keyframes

	from、to分别代替0%、100%，支持把多个状态写在一行，如
	
		@keyframes pound {
  			from，to { transform: none; }
  			50% { transform: scale(1.2); }
		}
	
	**step函数**实现分步过渡，分步指的是两个关键帧之间，而不是所有的步数
	
7. animation-play-state

	取值有`running`和`paused`。注意animation设置的位置。
	



