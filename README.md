<div align="center">

# 媒体平台 · 管理端

短视频平台的后台管理系统，用来管理视频、评论和用户。

![Vue](https://img.shields.io/badge/Vue-2-4FC08D?logo=vuedotjs&logoColor=white)
![Element UI](https://img.shields.io/badge/Element%20UI-2-409EFF?logo=element&logoColor=white)
![Vue CLI](https://img.shields.io/badge/Vue%20CLI-5-4FC08D?logo=vuedotjs&logoColor=white)

<img src="docs/images/video.png" width="800" alt="视频管理">

<img src="docs/images/user.png" width="800" alt="用户管理">

</div>

> [!NOTE]
> 这是 2022 至 2023 年的个人学习项目，已停止开发，部分功能没有做完，不要直接用于生产环境。

## 相关仓库

| 仓库 | 说明 |
| --- | --- |
| [media-platform](https://github.com/GnaixEuy/media-platform) | 后端 v1：Spring Cloud 微服务，配套现有客户端 |
| [media-platform-v2](https://github.com/GnaixEuy/media-platform-v2) | 后端 v2：重构版，配套管理端 |
| **media-admin**（本仓库） | 管理端：Vue 2 + Element UI |
| [media-user-client](https://github.com/GnaixEuy/media-user-client) | 客户端：Flutter，对接后端 v1 |

## 功能

| 页面 | 内容 |
| --- | --- |
| 视频管理 | 视频列表、按发布者 ID 搜索、设为私密、删除、调整推荐权重，查看和删除评论 |
| 用户管理 | 用户列表、按昵称或手机号搜索、删除用户 |
| 平台信息 | 项目简介和相关链接 |

## 技术栈

Vue 2、Vue Router 3、Vuex 3、Element UI、Axios、Vue CLI 5

## 运行项目

管理端对接的是 [media-platform-v2](https://github.com/GnaixEuy/media-platform-v2) 的 `admin` 模块。先按它的说明启动 `admin`，端口为 8000，只需要 MySQL。

1. 克隆项目并安装依赖，已在 Node.js 18 下验证

   ```bash
   git clone https://github.com/GnaixEuy/media-admin.git && cd media-admin
   ```

   ```bash
   npm ci
   ```

2. 启动，然后打开 <http://localhost:8080>

   ```bash
   npm run serve
   ```

后端地址写在 `src/api/request.js` 的 `baseURL`。构建生产版本用 `npm run build`。

## 项目结构

```text
src
├── api           # 接口封装
├── components    # 顶栏和侧边栏
├── router        # 路由
├── store         # 登录用户状态
├── utils         # Cookie 存取
├── views         # 页面
└── permission.js # 路由守卫
```

## 已知问题

- 登录校验被注释掉了，打开就能操作，访问登录页会直接跳回首页。后端的 `admin` 模块同样没有鉴权，不要部署到公网
- 分页不生效：请求没有传对页码参数，翻页后仍然显示第一页
- 「查看点赞人员列表信息」没有反应：弹窗代码被注释，后端接口也会报错
- 推荐管理页面还是按 v1 的接口写的，没有数据，也没有放进菜单；推荐权重请在视频管理里调整
- 控制台页面是空白的
