# 一、Request 模块简介

1. **request模块**：python中原生的一款基于网络请求的模块，用于模拟浏览器向服务器发送请求。（类似于postman功能）
 
2. **使用步骤**：
   * 指定url（统一资源定位符）
   * 发起请求
   * 获取响应数据（通常是html文件）
   * 持久化存储
3. **requests.get(url, params, headers)**
   * 用于向url发送get请求,
   * params为字典类型;
   * headers为请求头,常用于修改user-agent来进行UA伪装.
  ** requests.post(url, params, json, headers)`**
   * 用于发送Post请求
   * 其他参数与requests.get类似