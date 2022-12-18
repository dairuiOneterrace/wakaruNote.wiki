# 12月18日 开发笔记

## 关于数据库 我都做了什么：

1、删除了原有的数据库model文件，新建了sequelize框架（包括4个文件夹：models，config，migrations，config。是命令自动生成的。）
然后顺便把config里的develop信息改成我本地的数据库。在这里可以准备三个环境的数据库。可以配置每次启动app用哪个环境，这个配置我没来得及做，教程见[这里](https://blog.csdn.net/qq_43850819/article/details/107234795)


2、在数据库里直接手动修改alluser table，新增了三个field：

* emailVerifiedAt（登陆功能要用）、

* createdAt和

* updatedAt（两个时间戳，方便统计用户登陆时间，也是sequelize生成model默认自带的。当然也可以false掉，但是我觉得很有用，所以就留着了）。


3、回到项目，在terminal使用以下命令：


```
npx sequelize-cli model:generate --name alluser --attributes username:string,password:string,email:string,emailVerifiedAt:date,birthday:date,postalcode:integer,cityid:integer,townshipid:integer,status:string,usertype:string
```


这个命令的意思就是新建一个model，名字就是alluser。（和table同名）

_注意id、createdAt、updatedAt三项本来我们的表格里是有的，但是这里不需要写。原因是sequelize默认会帮我们追加。我们的表格里，每个表格里的id只要是主键，就最好不要叫其他名字（比如taskID之类的），不然sequelize会报错重复primarykey。有解决方式，但是需要重新做model，很麻烦。_

4、上面的命令自动生成了两个文件：

```
New model was created at /Users/userpc/Desktop/わかる/wakaruConsole/models/alluser.js .
New migration was created at /Users/userpc/Desktop/わかる/wakaruConsole/migrations/20221218135637-create-alluser.js .
```


一个是model，一个是migration。

但是生成的有一点不符合我们已有的table，所以要小小的修改一下。

5、修改alluser.js：
在模型后面的属性里追加一个tableName（代码注释有）。

修改20221218135637-create-alluser.js：把email属性设置成unique（代码注释有）。

另外，sequelize会在这两个文件里自动把alluser变成allusers，我不是很习惯，而且容易报错。就把所有s去掉了。


6、模型建立好之后，要先运行
`npx sequelize-cli db:migrate`
这样才将我们的模型和数据库中实际的table对应起来。

7、然后在app.js中，引入我们做好的模型并且sync


```
const exisUser = require("./models").alluser;

exisUser.sync();
```

这样就可以开始使用了。

## 查三个表

Q：如何查三个表，比如：exisUser表格、task表格、userTask表格？


A：

* 首先在数据库中准备好三个三个表格。
* 然后用上面的方法逐一生成模型（注意每个Datatype一定要写对。比如到底是integer还是string。并且生成之后如果有不符合的地方记得手动修改。
* 然后在app.js中引入：

```

//DATABASE MODELS 导入所有模型

const exisUser = require("./models").exisUser;
const task = require("./models").task;
const userTask = require("./models").userTask;

//ASSOCIATION 定义关联。exisUser和task属于多对多的关系，通过userTask连接，按照如下定义
exisUser.belongsToMany(task, { through: userTask, foreignKey: 'userID'});
task.belongsToMany(exisUser, { through: userTask, foreignKey: 'taskID'});

//sync all the models
exisUser.sync();
task.sync();
userTask.sync();

```

这样就可以使用查询了。比如我会通过userID展示task id和name：


```
// ログイン成功後のページ
app.get("/", authMiddleware, async (req, res) => {
  const user = req.user;

  const userInfo = await exisUser.findOne({
    where: { id: user.id },
    include: [{
      model: task
      // as: 'SiteArticle' 如果定义了as可以写在这里
  }]
  });

```

## 关于邮件认证功能：

现在是通过ethereal.email做的假的，可以在线确认邮件的情况。不是真的发邮件。


## 其他

因为我只做了登陆、注册用的alluser数据库模型，其他event之类的还没有做，所以原来的db.js以及原始的SQL查询功能还保留着没动。





