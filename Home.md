> 除了layui需要的固定格式,
其余接口都返回固定格式;
{
    "success": true,//为true,代表成功,
     "message": "",//弹框信息
     "data": null //返回数据
}
登录接口:(type:0,学生 1,老师)
url:<%=basePath%>login
学生登录参数: {"username":" lisi","password":"123456","type":"0"}
教师登录参数: {"username":" zhangsan","password":"123456","type":"1"}
