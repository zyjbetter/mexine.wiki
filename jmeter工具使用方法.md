1.jmeter特性：
	开源应用程序：
	用户友好的GUI：
	支持各种测试方法：负载测试，分布式测试，功能测试等
		Web:http,https,soap
		数据库：jdbc,ldap,jms
		mailL:pop3
	支持多种协议：支持HTTP,JDBC,LDAP,SOAP,JMS,FTP等
	模拟：可以使用虚拟用户或者唯一用户模拟多个用户，以便对正在测试的web应用程序产生大量的负载。
	框架：多线程框架
	远程分布式测试：jmeter具有分布式测试的主从概念。其中主服务器将在所有从服务器之间分配测试，而从服务器将针对服务器执行脚本。
	测试结果可视化：结果可以通过图形表格，树形和报告等形式查看
2.工作流程
3.测试计划
线程组，逻辑控制器，样本生成控制器，监听器，定时器，断言和配置元素

4.jmeter函数
${__function(var1,var2,var3)}

例子：${__log("message")}
${__time(MMddhhmmss,test)}当前时间
${__Random(1,10,a)}
${__CSVRead(D:\login.txt,1)}读取CSV文件，里面可能存储了用例
CSV file to get values from | *alias  指${__CSVRead(,)}中（）内的第一个参数，调用文件logins.txt的地址
CSV文件列号| next| *alias 指${__CSVRead(,)}中（）内的第二个参数，调用文件logins.txt中第几列的参数，注意第一列为0，第二列为1，依此类推。。。

${__StringFromFile()}从一个文件中取到一个字符串一般不填2,3,4个参数（代表直接读取全文件）
被读取文件的扩展名为dat
${__StringFromFile(D://test#'.'dat,a,2,4)}第一个参数：完整路径名，注意.符号要转义，#代表3,4个参数的，参数3是开始，参数4是结束，参数2是存放结果的变量…….前提是有多个重名的文件test1.dat,test2.dat,test3.dat,test4,.dat  会按照函数里面写的内容从第二个文件开始，到第四个文件结束
${__counter(FALSE,test)}test函数的全局计数器TRUE是每个用户的计数器
${__intSum(1,100,test)}用于计算多个(2个)整数的和；最后一个参数是函数名称
${__threadNum()}线程数
${__machineName()}电脑名称
${__log()}
${__split(abcdef,g,d)}被分割字符，变量名，分隔符
${__V(dvc,234)}变量，变量的默认值
${__XPath(D:\eclipse-workspace\MAppAnalysis1,project/target[5]/concat[1]/footer)}文件位置，xpath定位语句
${__eval${SQL}}计算一个参数表达式的值
	Table=mytable Column=username Username=dennis
	SQL=select ${column} from ${table} where userid='${username}'
	则${__eval${SQL}}得到的值为select username from mytable where uername='dennis'
${__evalVar${sql}}函数可以将计算后的值存放到一个参数中
${__BeanShell(a,b)}函数允许用户运行一段自定义的BeanShell函数，脚本可以用来设置JMeter的属性和参数值，也可以返回数据。BeanShell是一种非常灵活的脚本方式。参数2为存放结果的变量名
${__javaScript(a,b)}
第一个参数：JavaScript代码片段,待执行的JavaScript代码片段。例如：
                1、new Date()：返回当前日期和时间
                2、 Math.floor(Math.random()*(${maxRandom}，+1))：在0 和变量maxRandom之间的随机数                        3、${minRandom}+Math.floor(Math.random()*(${maxRandom}-${minRandom}+1))：在变量 minRandom和maxRandom之间的随机数"${VAR}"=="abcd
第二个参数：变量名，重用函数计算值的引用名
${__regexFunction()}
Regular expression used to search previous sample - or variable.用于解析服务器响应数据的正则表达式
Template for the replacement string, using groups from the regular expression. Format is $[group]$. Example $1$.
Which match to use. An integer 1 or greater, RAND to indicate JMeter should randomly choose, A float, or ALL indicating all matches should be used ([1])
Between text. If ALL is selected, the between text will be used to generate the results ([""])
Default text. Used instead of the template if the regular expression finds no matches ([""])
Name of variable in which to store the result (optional)
