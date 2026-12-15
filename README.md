# 基于SpringBoot+Vue的文献共享平台的设计与实现

**项目编号** `A-136`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-136，基于SpringBoot+Vue的文献共享平台的设计与实现」。具体材料以回复为准。

## 项目简介

搭建简易实用、轻量化的文献共享平台，采用 Vue3 + Spring Boot + MySQL 技术栈，前后端分离开发。

系统围绕用户服务、文献资源、系统管理三大核心模块，实现文献上传/下载/检索、积分机制、权限分级、文献审核等功能。

为管理员提供用户、仪表盘、Literature、Announcements、分类、角色等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 适用角色

- **管理员**　系统管理者，负责用户审核、文献审核、分类/标签/公告管理、数据统计。
- **普通用户**　平台使用者，可注册登录、上传下载文献、管理个人信息、使用积分系统。

#### 核心功能

**认证模块**

- **用户注册**　用户名、密码、昵称、邮箱注册，注册后需管理员审核。
- **用户登录**　用户名+密码登录，返回JWT令牌。
- **密码修改**　登录后可修改密码。

**用户服务模块**

- **个人信息管理**　修改头像（图片上传组件）、昵称、邮箱、手机号。
- **积分管理**　查看积分余额，查看积分变动记录（上传获得/下载消耗/管理员赠送）。
- **我的上传**　分页查看已上传文献列表及审核状态。
- **我的下载**　分页查看已下载文献列表。

**系统管理模块（管理员）**

- **用户管理**　分页查看所有用户，审核注册申请（通过/拒绝），禁用/启用账号。
- **文献审核**　分页查看待审核文献，审核通过/驳回（填写驳回原因），已上线文献下架。
- **分类管理**　文献分类的增删改查，支持父子级分类。
- **标签管理**　文献标签的增删改查。
- **公告管理**　发布、编辑、删除系统公告。
- 系统概览卡片（总用户数、总文献数、今日上传数、今日下载数）。
- 文献上传趋势图（近12个月，折线图）。
- 用户注册趋势图（近12个月，柱状图）。
- 文献下载Top10排行（横向柱状图）。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

- **展示列**　分类名称 / 分类描述 / 父分类ID，0为顶级 / 排序号 / 创建时间。

- **展示列**　父菜单ID，0为顶级 / 菜单名称 / 路由路径 / 图标 / 排序 / 状态: 0-禁用 1-启用 / 备注 / 创建时间。

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **索引**　主键与常用查询字段（如 sys_role、sys_menu、sys_role_menu）建立索引，11 张表带显式索引定义。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。

#### 系统设计

- **构建工具**　Maven（后端）+ Vite（前端）。

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:11](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-136/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-136/01.jpg)
[![演示视频 00:21](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-136/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-136/02.jpg)

[![演示视频 00:23](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-136/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-136/03.jpg)
[![演示视频 00:33](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-136/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-136/04.jpg)

[![演示视频 01:01](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-136/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-136/05.jpg)
[![演示视频 01:18](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-136/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-136/06.jpg)

[![演示视频 01:32](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-136/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-136/07.jpg)
[![演示视频 01:46](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-136/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-136/08.jpg)

[![演示视频 02:01](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-136/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-136/09.jpg)
[![演示视频 02:15](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-136/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-136/10.jpg)

图片来自演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-136」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
