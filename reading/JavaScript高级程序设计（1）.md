# 第4章 变量、作用域和内存问题

## 1. 基本类型和引用类型的值

1. 变量可能包含两种不同数据类型的值：基本类型值和引用类型值
2. 基本类型值指的是简单的数据段，引用类型值指那些可能由多个值构成的对象
3. 五种基本数据类型：Undefined、Null、Boolean、Number、String
4. 对于引用类型的值，我们可以为其添加属性和方法，也可以改变和删除其属性和方法
5. 复制变量值：基本类型会开辟新的空间，引用类型指针指向存储在堆中同一个对象
6. ECMAScript 中所有函数的参数都是**按值传递**的
7. 检测类型

	1. typeof：检测基本类型值，确定一个变量是字符串、数值、布尔值还是undefined得最佳工具，若变量值是一个对象或null，返回`object`
	2. instanceof：检测引用类型值。语法`variable instanceof constructor`
	
## 2. 执行环境及作用域

1. 作用域链(scope chain)

	保证对执行环境有权访问的所有变量和函数的有序访问。作用域链的前端,始终都是当前执行的代码所在环境的变量对象。如果这个环境是函数,则将其活动对象(activation object)作为变量对象。活动对象在最开始时只包含一个变量,即 arguments 对象(这个对象在全局环境中是不存在的)。作用域链中 的下一个变量对象来自包含(外部)环境,而再下一个变量对象则来自下一个包含环境。这样,一直延 续到全局执行环境;全局执行环境的变量对象始终都是作用域链中的最后一个对象。





# 第7章 函数表达式

1. 定义函数的两种方式

	1. 函数声明
	
		重要特征：函数声明提升（function declaration hoisting），即可以把函数声明放在调用它的语句后面。
		
	2. 函数表达式：使用前必须先赋值
	
	3. Firefox、Safari、Opera给函数提供了一个非标准的name属性，通过该属性可以访问到给函数指定的名字

2. 递归

	0. 解决引用错误

	1. arguments.callee 是一个指向正在执行的函数的指针（严格模式）
	
		
			function factorial(num) {
				if(num <= 1) {
					return 1;
				} else {
				return num * arguments.callee(num-1);
				}
			}
	
	2. 命名函数表达式(非严格模式)
	
		    var factorial = (function f(num){            	if (num <= 1){                	return 1;        		} else {            	return num * f(num-1);			   	}		    });

3. 闭包

		
	    
	