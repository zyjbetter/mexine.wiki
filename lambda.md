定义：A function (or a  subroutine) defined,and possibly called ,without being bound to an identifier.
一个不用被绑定在一个标识符上，并且可以调用的函数。
一段带有输入参数的可执行语句块。

一般版本：
(Type param1,Type param2,…,typeN paramN) ->{
Statment1;
Statement2;
…
Return statmentM;
}


参数类型省略版本：
(param1,param2,…,paramN) ->{
Statment1;
Statment2;
Statment3;
…
Return statmentM;
}

参数只有一个的时候可以省略小括号：
Param1 ->{
Statment1;
Statment2;
…
Return statmentM;
}


只包含一条语句的时候可以省略大括号，return和语句结尾分号。
Param1 -> statement

Lambda表达式眼中的外部世界

可以访问给它传递的参数，也能自己内部定义变量。但是却从来没看到其访问它外部的变量。
lambda表达式其实是快速创建SAM接口的语法糖，原先的SAM接口都可以访问接口外部变量，lambda表达式肯定也是可以（不但可以，在java8中还做了一个小小的升级，后面会介绍）。



lambda眼中的this

在lambda中，this不是指向lambda表达式产生的那个SAM对象，而是声明它的外部对象