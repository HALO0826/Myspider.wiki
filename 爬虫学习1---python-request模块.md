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
   * headers为请求头,常用于修改user-agent来进行UA伪装

   **requests.post(url, params, json, headers)**
   * 用于发送Post请求
   * 其他参数与requests.get类似
4. 单用requests模块可以实现通用爬虫，用于爬取ajax和get获得的信息。
   * F12打开开发者模式，观察network变化，如果有xhr请求，看请求url、请求方式、content-type、和响应标头。 确定正确的requests方式。

   * 如果网页刷新出了新的内容，且url没有改变，则网页是以ajax方式更新内容，使用post方式获取服务器ajax响应