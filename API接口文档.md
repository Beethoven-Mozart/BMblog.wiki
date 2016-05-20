### API接口文档
#### API接口规范
API接口采用POST或GET进行，传输的数据格式为JSON。   

BMblog支持RESTful API。默认返回的Content-Type是：“application/json; charset=utf-8”。

* POST /uri 创建
* DELETE /uri/xxx 删除
* PUT /uri/xxx 更新或创建
* GET /uri/xxx 查看

** 前端： **

##### 错误返回格式
```
{
    "status": "Error",
    "error_code": "404",//出错代码
    "error_detail_code":"40401",//具体代码
    "error_message": "40401: File or folder not found at the specified path"//详细的出错信息
}
```

##### 成功返回格式
```
{
    "status": "OK",
    "result": "相应的结果"
}
```

##### API接口返回码

**全局返回码说明如下：**  

| 返回码 | 说明 | 
|:------------:|:--------------| 
| -1      | 系统繁忙，请稍候再试 | 
| 0 或 OK | 请求成功 | 
| 10001   | 执行SQL语句出错 | 
| 10002   | 非法请求 | 
| 10003   | 系统程序错误 | 
| 10004   | 执行SQL语句未达预期效果 | 

| 状态码 | 说明 | 
|:------------:|:--------------| 
| 200 或 空   | 请求成功，特殊状态码，默认不返回 | 
| 404       | 未找到请求目标 | 
| 502       | 服务器错误，查看是否缺少参数 |

#### API接口说明
逻辑代码路径：位于“znggj”解决方案中“znggj”项目中的“Controllers”目录下。
* Controllers\UserController.cs 处理与用户权限相关的逻辑
* Controllers\ValuesController.cs 处理网站基本信息

**获取网站基本信息**
请求方式：GET
API支持格式：json 
请求参数：无
返回参数：

| 参数名 | 类型 | 描述 | 
| ------- | ------ | ----------- | 
| site_title | string | 系统名称 |  
| site_url | string | 网站地址 | 
| api_url | string | API地址 | 
| company | string | 公司名称 | 
| version | string | 系统版本号 | 
| version_type | string | 系统版本类型 | 



| 参数名 | 类型 | 必填 | 描述 | 默认值 | 
| ------- | ------ |:------:| ----------- | ----- | 
| site_title | string | 是 | 系统名称 | 无 | 
| site_url | string | 是 | 网站地址 | 无 | 
| api_url | string | 是 | API地址 | 无 | 
| company | string | 是 | 公司名称 | 无 | 
| version | string | 是 | 系统版本号 | 无 | 
| version_type | string | 是 | 系统版本类型 | 无 | 
