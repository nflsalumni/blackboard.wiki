vitual box虚拟机加ubuntu
https://www.virtualbox.org/wiki/Downloads
http://www.ubuntu.com/download/desktop
视频24：25开始逐步安装
 
路由部分：

1. meteorpad 删除除主体外所有。
左边加包裹：iron router
```js
/client/app.js
Router.route('/', function () {
  this.render('Home', {
	data: function () { return Items.findOne({_id: this.params._id}); }       ##①
  });
});
```
定义了根（homepage）
 
2. 删除①，换上

```js
Router.route('/', {
  template: 'homeTemplate'
});
```

新式写法，此时未定义homeTemplate
 
3.定义home 模板：

```html
main：
<template name= 'homeTemplate'>
Hello
</template>
```

可以见到Hello，这两步运行成功。
 
4. 路由需要装载一定的数据，才能把这些数据在模板上显示出来。
`/client/app.js` 改为：

```js
Router.route('/', {
  template: 'homeTemplate',
  data: function () {
	return {name: '233', age: 23};     	#在这里定义了一个数据
  }
});
```

main：

```html
<template name= 'homeTemplate'>
<div>name:{{name}}</div>      	<!-- 此处{{name}}就是模板中的name -->
<div>age:{{age}}</div>      	<!-- 此处{{age}}就是模板中的age -->
</template>
```

此时在网页上代替Hello，显示了输入的名字和年龄。这个模板就提取了数据。
5.把数据库改成一个流动的数据集。
`/common.js`

```js
Students = new Mongo.Collection("student");  //设定数据集
```

`/client/app.js` 改为：

```js
Router.route('/', {
  template: 'homeTemplate',
  data: function () {
	return Students.findOne();    	    #联系到common.js中的数据集
  }
});
```

转战本地
 
本地解决路由器问题：
1. 在本地ssh上输入：

```bash
meteor create router-demo-app  	#创建应用
cd router-demo-app            	#移到应用
meteor                      	#进入全新的meteor程序
```

对应网页：localhost:3000

2. 新开一个ssh窗口

在router demo app状态下 meteor add iron:router
加载后网页和之前一样改变。
3.键入 atom .	打开atom编辑器
删除原文件router-demo-app.js和主题设计部分
新建文件夹client 和 server
server文件夹下创建文件 collection.js:

```js
Students = new Mongo.Collection('student');
```

4.client文件夹下创建文件 routes.js

```js
Router.route('/', {
  template: 'home',
  data: function () {
	return Students.findOne();       	
  }
});
```

和之前一样。
#findOne():没有任何查询条件；只要集合中有一条记录，就把所有记录中的第一条拿过来。
5. client文件夹下创建文件夹templates
templates文件夹下创建文件home.js和home.html
home.html:

```html
<template name= 'home'>
  <ul>
  <li>Name:{{name}}</li>      	
  <li>Age:{{age}}</li>	
  </ul>
</template>
```

此时对应网页已经显示出了Name和Age。
6.开发者选项再输入Students，就显示了此条数据集合的信息。
此时在开发者选项接着输入Students.insert({name: 'Wangwu', age: 999})
#insert指令不止在浏览器中插入，还在服务器中插入了数据。即浏览器和服务器数据同步。
回车即可看到网页上name和age后跟上了这一条数据。
基本路由达成！
 
延伸做第二个路由（关于页面）：
1.router.js接着写：

```js
Router.route('/about', {
  template: 'about',
});
```

2. templates文件夹下创建文件about.html

```html
<template name='about'>
  <h1>About Us</h1>
</template>
<!-- /about代表域名为localhost:3000/about   的网页。此时显示了About Us。-->

```

 
meteor package:
autopublish:服务器端有任何数据，直接推送到客户端。服务器和客户端重复。软件开发阶段使用，软件发布必需去掉。
insecure:所有数据同步且公开。就算服务器端和客户端数据不同步，如果向服务器端索取数据，还是会给你。也要去掉。
去掉后此时开发者工具Student.insert()就被拒绝。
server文件夹下创建文件perimission.js:
Ex1) 设定访问规则

```js
Students.allow({                   	#集合名：Students
  insert: function (userId, student){    	#函数参数是userid和文档本身
     	if(isHeadmaster(userid)){         	#示例：校长才能插入
     	  return true;
     	}
     	else {
     	  return false;
     	}
  }
});
```
 
Ex2)判定文件

```js
Students.allow({                   	
  insert: function (userId, student){    	
     	if(student.name !== undefined && student.age !== undefined){         	
     	  return true;
     	}
     	else {
     	  return false;
     	}
  }
});
```

如果在加入文档时，只有当客户端来的数据都有学生姓名和年龄时才通过

3. 解决Students not defined 问题：
在client和server上方新建一个both文件夹，表示服务器和客户端共享的，随后把collection.js:

```js
Students = new Mongo.Collection('student');
```

文件转移到both下方
#文件加载是有顺序的。

4. 此时在开发者选项接着输入Students.insert({name: 'Wangwu', age: 999})
此条信息被发送到服务器端。
验证：
在本地`router-demo-app` 后输入命令 `meteor shell`
#可以在客户端进入服务器端的执行环境。
输入`Students.findOne(),` 出现刚刚插入的那条信息。
输入`Students.find().fetch()` 出现所有输入过的信息。
 
发布和订阅
告诉客户端我可以提供给你哪些信息，然后客户端告诉服务器端我需要什么信息。（缺一不可）
1. 服务器端publish
server文件夹下建立`publish.js`

```js
Meteor.publish('allGoodStudents', function(){    	
  return Students.find();
})
// publish用法：第一个参数'allGoodStudents'是publish的名字，第二个是对应条件
// 假设所有学生都是好学生。
```

`Students.find()`: `collection.find()` 指向一个索引cursor，此时不能用`find.fetch()`或者`findOne`.
2.客户端subscribe
先在开发者工具里面试：
键入`Meteor.subscirbe('allGoodStudents')，`此时得到数据。
3.正式编辑路由：router.js

```
Router.route('/', {
  waitOn: function() {
     	return Meteor.subscirbe('allGoodStudents');
},
  template: 'home',
  data: function () {
	return Students.findOne();       	
  }
});
```

#加粗的为新加部分。waitOn:直到服务器向客户端送完数据(下载完毕)，才显示出来。
Ex)要订阅多个东西：形成数组。

```
  waitOn: function() {
     	return [
     	  Meteor.subscirbe('allGoodStudents'),
  	Meteor.subscirbe('allTeachers')
     	  ];
},
```

4. 增加loading模板
router.js:

```js
Router.route('/', {
  loadingTemplate: 'loading',
  waitOn: function() {
     	return Meteor.subscirbe('allGoodStudents');
},
  template: 'home',
  data: function () {
	return Students.findOne();       	
  }
});
```

在templates新建文件loading.html:

```html
<template name='loading'>
  loading very hard, please wait...
</template>
```

即可见效。
 
Ubuntu装好后：

1. 从左上角图标，找到terminal，输入：sudo apt-get update
2. 用ubuntu自带的火狐浏览器进入meteor.com
复制curl https://install.meteor.com/ | sh, 粘贴到刚刚更新完成的终端中。
3. 下载atom。网址：atom.io。下载.deb（ubuntu软件包）
默认保存在home/download里面。双击打开，安装。
4. 此时在终端输入：meteor等，可看见此时已经建立完成的本地环境。
 

