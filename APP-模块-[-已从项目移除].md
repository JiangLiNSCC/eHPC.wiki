
**计划将 APP 模块的相关功能移到另一项目中实现**

***


APP 模块的核心是： 其他的用户（其他天河用户或网站用户 web_user ）可以通过 APP API 来进行指定的任务的执行。

对应的后台命令和作业以 对应的 app_user 的身法在天河上运行 。 
（× 对于设置为Open 的 APP 和 天河用户 ， 则在天河用户的目录下运行 ）
而命令和脚本模板由 app_user 提供 。 

* 危险模式
  用户上传输入文件，设置参数
* 安全模式
  在危险模式的基础上进行用户运行环境的隔离 。 

先不考虑安全性，实现一个功能演示的模板。 

需要的其他 API 支持 ： 

* 账户认证 Auth (需增加非天河用户的认证)
* 文件传输 File
* 命令执行 Command
* 作业提交 Job
* 费用管理 Cost * 

# API LIST


* GET app/?FROM=0?TO=33
* GET app/\<app-name>
* POST app/\<app-name>
* PUT app/\<app-name>/\<pid>/\<file-name>
* POST app/\<app-name>/\<pid>
* POST app/\<app-name>/\<pid>?submit=yes
* GET app/\<app-name>/\<pid>
* GET app/\<app-name>/\<pid>/\<file-name>

## GET app/?FROM=0?TO=33

获得 APP list , 如果 app 数量太多 ， 则只显示 前 10个 ， 或显示 From 到 TO 的 数量 ， 但不显示超过 20 个结果 

## GET app/\<app-name>

获得某个 app 的信息 ， 需要提供 data信息如下 ： 

```
data = {
    author/pusher : xxx , website : xxx , email : xxx , type : xxx , info : xxx  ， img : xxx 
}
```
用以说明网站的信息。如作者/发布者 ， 网站 ， 联系邮箱 ， 类型（免费，收费，），描述，图标 ;

还有用户使用此APP 的情况 。 授权状态 ， 作业状态  …… 

## GET app/\<app-name>？From=date0?To=date1?

根据日期，获得历史作业列表,

## POST app/\<app-name>

创建新的作业空间，并生成提交脚本 ， 获取唯一的 APP-JOB-ID 

需提供数据

```
 data = {
job_args = { } , # 传递给作业系统的参数 
app_args = { } , # app 自定义参数 ；app_author 可提供编辑模板
}
```

另可提供fork 的方式，即从已有的任务fork 出新的任务。

## PUT app/\<app-name>/\<pid>/\<file-name>

上传输入文件  ， 为 file API 的封装

## POST app/\<app-name>/\<pid>

修改已经分配PID的任务的参数

## POST app/\<app-name>/\<pid>?submit=yes

[修改已经分配PID的任务的参数]，并提交任务

## GET app/\<app-name>/\<pid>

获取某个任务的信息

## DELETE app/\<app-name>/\<pid>

取消某个任务作业

## GET app/\<app-name>/\<pid>/\<file-name>

下载某个任务对应的文件

## API FOR APP AUTHOR 

来需要提供一些API 给 APP 的管理员：

× APP 发布
× APP 授权给用户

# modles 

至少需要两个 modle , 一个用来存储 app , 一个用来存储 app_job ;




