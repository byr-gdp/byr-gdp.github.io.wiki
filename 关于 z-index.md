
参考：没人告诉你关于z-index 的那些事 http://www.w3cplus.com/css/what-no-one-told-you-about-z-index.html

1. z-index设置无效的解决方案（初级）：

z-index值越大，越靠前。但是z-index属性只作用在被定位了的元素上。所以如果你在一个没被定位的元素上使用z-index的话，是不会有效果的。z-index会创建一个**堆叠的上下文（Stacking Contexts）**，我们可以理解为一个层。



2. 以下情况下会产生新的层（进阶）：

* 当一个元素位于HTML文档的最外层（<html>元素）
* 当一个元素被定位了并且拥有一个z-index值（不为auto）
* 当一个元素被设置了opacity，transforms, filters, css-regions, paged media等属性。
