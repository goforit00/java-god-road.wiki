### JSX语法
* JSX是HTML和JavaScript混写的语法，当遇到<，JSX就当HTML解析，遇到{就当JavaScript解析。
* http://www.css88.com/archives/5632

### ReactJs
* http://www.ruanyifeng.com/blog/2015/03/react.html
* 组件类只能包含一个顶层标签，否则也会报错。


### JS
* 函数中的this: http://www.ruanyifeng.com/blog/2010/05/dropout_entrepreneur.html  函数中的this指向调用者的上下文
* js闭包 http://www.ruanyifeng.com/blog/2009/08/learning_javascript_closures.html

* js闭包 样例讲解：http://coolshell.cn/articles/6731.html
第三个例子解释：因为一个方法体重的多个闭包方法体的环境上线文是想通的，所以result.push( function() {alert(item + ' ' + list[i])} ); 最后push到result中的每个function用到的i都会变为4。所以才有最后的结果