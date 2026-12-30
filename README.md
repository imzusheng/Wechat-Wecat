<h1 align="center">WeCat</h1>

<p align="center">
  <a href="https://zusheng.cc">zusheng.cc</a>
</p>

> 历史归档项目：旧域名 `*.zusheng.club`（原在线站点、图床与博客链接）已下线，仅保留源码参考。最新项目见 [zusheng.cc](https://zusheng.cc)。

### 介绍

* 基于 Vue.js 全家桶 + WebSocket + Node.js + Koa2 + MongoDB 的即时聊天项目
* 功能部分参考微信，附加上一些有意思的功能。项目代码注释非常详细，是学习 Vue、Node.js、koa 一个不错的全栈入门项目。
* 项目前后端和部署独立完成，各种交互以及业务逻辑功能上有不完善的地方欢迎提出😄

### 目录结构

> 1. server 是服务器
> 2. public 是静态文件
> 3. db 是 MongoDB 导出备份
> 4. src 是项目文件夹

### 安装教程

> 1. 克隆项目 `git clone https://github.com/imzusheng/Wechat-Wecat.git`
> 2. cd 项目根目录，安装依赖 `npm install`
> 3. 运行服务 `npm run serve`
> 4. cd ./server，再安装服务器依赖 `npm install`
> 5. 导入数据库 `mongorestore -d wecat ./db`
> 6. 运行服务器 `npm run dev`

### 测试账号

> userID：**test@163.com**  
> password：**a123456**

### TODO
- [x] 登录
- [x] 防止重复登录
- [x] 最近登录时间
- [x] 最近登录地点（省-市-区）
- [x] 注册（邮箱验证）
- [x] 找回密码（邮箱验证）
- [x] 选择用户头像
- [x] 登出
- [x] 好友点对点聊天
- [x] ws心跳连接与掉线重连
- [x] 好友上线和下线提示
- [x] 加好友及验证好友请求
- [x] 好友请求通知
- [x] 未读消息提示
- [x] 搜索用户
- [x] 用户个性化配置
- [x] 聊天记录懒加载
- [x] 好友输入状态实时更新
- [x] 网站标题实时显示未读消息条数
- [x] 最近聊天的好友置顶
- [x] 后台管理
- [x] 聊天图片与文件上传（分片上传）
- [x] 聊天图片与文件预览和下载
- [ ] 群聊
- [x] 用户资料卡
- [ ] 删除好友
- [ ] 创建群
- [ ] 群资料卡
- [ ] 加群
- [ ] 退群

### 相关技术栈

* **VueCli 3**
* **Vuex**
* **Node.js**
* **Element-ui**
* **axios**
* **MongoDB**
* **koa2**
* **WebSocket**
* **ws**

### 笔记与总结

* 多文件分片上传
* Vue Router History 模式下在网站非根目录部署
* js 键盘监听实现 ctrl + enter 组合键发送消息
* 利用 ES6 Module 封装一个自己的 WebSocket 服务

### 关于

* 邮箱 **imzusheng@163.com**
* [个人主页](https://zusheng.cc)
* [GitHub](https://github.com/imzusheng/Wechat-Wecat)
