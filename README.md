# 基于PHP的企业人事信息管理系统

**项目编号** `A-041`  
**技术栈** 见项目说明

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-041，基于PHP的企业人事信息管理系统」。具体材料以回复为准。

## 项目简介

本系统面向中小微企业，提供一站式的企业人事信息管理解决方案。系统采用 PHP + MySQL 技术栈，前端使用 HTML + CSS + JavaScript，区分前台门户网站与后台管理系统两端。

为管理员提供认证、首页、角色、考勤、员工、菜单等后台管理能力，保证基础数据可维护、业务记录可追溯。

**功能范围覆盖**　员工档案管理、部门与岗位设置、入离职办理、合同到期提醒、考勤记录、薪资台账。

#### 适用角色

- **超级管理员（admin）**　拥有所有权限，包含菜单管理、角色管理、为角色分配菜单等系统配置权限。
- **HR 管理员（hr）**　负责员工、部门、考勤、薪资、奖惩等业务管理。
- **普通员工（employee）**　可以查看个人信息、考勤、薪资，提交考勤打卡。

#### 核心功能

**前台门户网站**

- **首页**　公司介绍 / 轮播图 / 公司动态 / 招聘信息。
- **关于我们**　企业文化、团队介绍。
- **新闻动态**　公司公告 / 行业资讯（列表 + 详情，分页）。
- **招聘信息**　在招岗位列表（分页）+ 详情。
- **联系我们**　地图、联系方式、留言提交。
- **用户登录入口**　跳转后台登录。

**登录注册**

账号密码登录、注册（新用户默认普通员工角色）。登录页主题背景图，专业商业风格。

**仪表盘（首页）**

员工总数 / 部门数 / 考勤数 / 薪资总额（数字卡片）。近 12 个月入职趋势（折线图）。

**员工管理**

- **员工列表（搜索**　姓名/工号/部门/在职状态，分页）。
- **字段**　工号、姓名、性别、出生日期、身份证号、手机号、邮箱、部门、岗位、入职日期、学历、状态、头像。

- **字段**　部门名称、部门主管、联系电话、描述。

**考勤管理**

- 考勤列表（按月份/部门/员工筛选，分页）。
- **考勤状态**　正常 / 迟到 / 早退 / 缺勤 / 请假。

**薪资管理**

- 薪资列表（按月份/员工筛选，分页）。
- **字段**　员工、月份、基本工资、绩效、奖金、扣款、实发工资、发放时间。

**奖惩管理**

- 奖惩记录列表（搜索员工/类型，分页）。
- **字段**　员工、类型（奖励/惩罚）、原因、金额、发生日期。

公告列表 / 新增 / 编辑 / 删除（图片上传封面）。

招聘信息列表 / 新增 / 编辑 / 删除。

**系统管理**

- **菜单管理（隐藏菜单中的"菜单管理"项）**　树形菜单维护。
- **分配菜单（隐藏其中的菜单管理选项）**　为角色勾选可访问菜单。
- **用户管理**　管理员账号 CRUD，分配角色。

**个人中心**

修改个人信息（姓名、邮箱、电话）。上传头像，上传后右上角同步显示。

code = 200 成功，401 未登录，403 无权限，500 错误。

**页面结构与交互**

- **所有页面共用同一套版式**　顶部为 navbar 导航条（品牌名 + 菜单 + 当前用户），主体为内容区，管理端页面在左侧多一列功能菜单，窄屏时自动收起。
- frontend/admin/emp-jobs.html｜公司招聘 - 企业人事信息管理系统 —— 管理端首页页面，内联脚本 3 段负责数据渲染。
- frontend/admin/home.html｜员工首页 - 企业人事信息管理系统 —— 管理端列表页页面，数据表格列为 日期、上班打卡、下班打卡、状态，内联脚本 4 段负责数据渲染。
- frontend/admin/login.html｜登录 - 企业人事信息管理系统 —— 登录页页面，内联脚本 1 段负责数据渲染。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。登录态校验通过装饰器注入到每个接口函数上。

本系统前端为静态页面，未使用前端框架，页面之间通过超链接跳转，数据由后端模板或接口直接渲染。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-041/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-041/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-041/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-041/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-041/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-041/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-041/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-041/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-041/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-041/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-041/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-041/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-041/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-041/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-041/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-041/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-041/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-041/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-041/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-041/10.jpg)

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
