## API LIST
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
用以说明网站的信息。如作者/发布者 ， 网站 ， 联系邮箱 ， 类型（免费，收费，），描述，图标 

## POST app/\<app-name>


需提供数据

```
 data = {
job_args = { } , # 传递给作业系统的参数 
app_args = { } , # app 自定义参数 ；app_author 可提供编辑模板
}
```

创建新的作业空间，并生成提交脚本 ， 获取唯一的 APP-JOB-ID 


## PUT app/\<app-name>/\<pid>/\<file-name>

上传输入文件  ， 为 file API 的封装

## POST app/\<app-name>/\<pid>

## POST app/\<app-name>/\<pid>?submit=yes

## GET app/\<app-name>/\<pid>

## GET app/\<app-name>/\<pid>/\<file-name>
