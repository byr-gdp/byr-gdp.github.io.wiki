# transition

## 简写形式

`transition: 1s 1s height ease;`分别对应`duration delay property time-function`

## 单个属性

1. `transition-property`
2. `transition-duration`
3. `transition-delay`
4. `transition-time-function`

## 具体效果

<http://leaverou.github.io/animatable/>

## 局限

1. `transition`需要**事件触发**，所以没法在网页加载时自动发生。
2. `transition`是一次性的，不能重复发生，除非一再触发。
3. `transition`只能定义开始状态和结束状态，不能定义中间状态，也就是说**只有两个状态**。
4. 一条`transition`规则，只能定义一个属性的变化，不能涉及多个属性。当存在多个属性时，用逗号隔开