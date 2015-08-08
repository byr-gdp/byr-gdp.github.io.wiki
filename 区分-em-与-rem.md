参考：何时使用 Em 与 Rem http://www.w3cplus.com/css/when-to-use-em-vs-rem.html

主要区别：

* `em` 单位基于使用他们的元素的字体大小。
* `rem` 单位基于 `html` 元素的字体大小。

需要注意：

* `em` 单位可能受任何继承的父元素字体大小影响。
* `rem` 单位可以从浏览器字体设置中继承字体大小。
* 除非你确定你需要 `em` 单位，否则使用`rem`单位。
