## 除了layui需要的固定格式,  
## 其余接口都返回固定格式;  
## {  
##     "success": true,//为true,代表成功,  
##     "message": "",//弹框信息  
##     "data": null //返回数据  
## }  
### 登录接口:(type:0,学生 1,老师)  
url:<%=basePath%>login  
学生登录参数: {"username":" lisi","password":"123456","type":"0"}  
教师登录参数: {"username":" zhangsan","password":"123456","type":"1"}  
### # 资料相关接口(无修改,弄错直接删除了重新添加):  
添加：url:<%=basePath%>material/add  
参数:title 标题,introduction 简介,files(一张图片,一个文件) post表单方式提交  
查询:url:<%=basePath%>material/search  
参数:key(可选),page,limit  
删除:url:<%=basePath%>material/delete  
参数:{"id":""}(json格式)  
### # 作业相关接口  
布置作业(没有修改,弄错直接删除重接上传)  
添加：url:<%=basePath%>twork/add  
参数:title 标题,content 作业内容,file(一个文件) post表单方式提交 
查询:url:<%=basePath%>twork/search  
参数:key(可选),page,limit  
此接口的key代表标题title
结束本次作业提交:url:<%=basePath%>twork/update  
参数:{"id":"","enable":"N"}(json格式)     
删除:url:<%=basePath%>twork/delete  
参数:{"id":""}(json格式)  
### # 批改作业相关接口:   
查询:url:<%=basePath%>swork/search  
参数:key(可选),page,limit  
此接口的key是个下拉列表,数据接口:url:<%=basePath%>twork/findYAll  
下载作业:url:<%=basePath%>swork/dowload
参数:{"id":""}(json格式)
接口说明:此接口就是改变一下服务器端的状态,你看看能下载的时候调用一下此接口就行  
作业打分:url:<%=basePath%>swork/score
参数:{"id":"","score":""}(json格式)  
### 学生签到相关接口  
查询:url:<%=basePath%>sign/search  
参数:key(可选),page,limit  
此接口的key是日期
### 学生提问相关的接口:  
查询:url:<%=basePath%>question/search  
参数:key(可选),page,limit  
老师回答提问:url:<%=basePath%>question/answer  
参数:{"id":"","answer":"xxxx"}(json格式)  

### 学生端的接口：  
学生提问:  
添加:url:<%=basePath%>question/add  
参数:{"realname":"xx","phone":"xxx","question":"xx"} 
我的提问:  
添加:url:<%=basePath%>question/myQuestion  
学生上传作业:
添加：url:<%=basePath%>swork/add  
参数:title 标题,content 作业内容,file(一个文件),ttid(一个下拉列表 url:<%=basePath%>twork/findYAll  ) post表单方式提交  
我的作业  
添加：url:<%=basePath%>swork/myWork  
参数:key(可选)(一个下拉列表 url:<%=basePath%>twork/findYAll  )
  

