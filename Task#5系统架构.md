项目采用MVC架构模式进行开发设计.
M(Model):模型，进行数据的存取和处理。
V(view)：视图层，由HTML+CSS组成， 是项目视图的代码片段，产生和用户进行交互的页面
C（controller）：控制器，用来实现PHP逻辑处理，调用M层和C层，将整个项目按照逻辑展示出来。


 因为项目使用PHP进行开发，所以采用了PHP的轻量级MVC框架——CodeIgniter。
在CI框架本身的类库和方法的基础上，完成项目的实现。
下面是项目的一些主要架构设计
![](http://image.baidu.com/detail/newindex?col=&tag=&pn=0&pid=24816059303&aid=408595979&user_id=413365817&setid=-1&sort=0&newsPn=&star=&fr=&from=2)

































在CI框架下System/library 。。 System/helper 两个目录下分别存放 CI框架或者自己定义的 类库和函数，可用于代码重用， 减少不同项目中的重复代码。 如（验证码类，分页展示类等）

Application目录下 存放的是 项目的一些配置，包括对数据库连接，默认控制器等配置 以及 Model controller view 三个子目录存放 对应的代码
Model 采用两个 php 文件，分别是
Article_model.php 完成对article表的存取操作 

Anonymous_model.php  对匿名表的操作，用来分配用户的匿名

User_model.php  对USER表的 存取操作，方便完成登陆，注册，密码修改等操作的数据处理。

comment_model.php  对comment表的存取操作，完成对文章评论的数据处理。

Message_model.php  对 私信表和 评论表进行查询， 用来完成消息提醒和私信功能



 Controller 部分
CAW_idnex.php   默认控制器， 展示论坛的首页部分。
User.php    用于完成， 注册，用户空间，密码修改的操作。
Message.php 完成 用户消息，私信功能
Anonymous.php 完成匿名区的功能
Forum.php   完成日常发帖模块。


View