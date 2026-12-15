# 基于SpringBoot+微信小程序的警务培训管理平台设计与实现

**项目编号** `A-247`  
**技术栈** SpringBoot

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-247，基于SpringBoot+微信小程序的警务培训管理平台设计与实现」。具体材料以回复为准。

## 项目简介

当前基层警务培训存在学习碎片化、管理不便捷、线下成本高、学习与实战脱节等问题。本平台依托微信小程序轻量化、易普及、无需安装的优势，设计并实现一款贴合警务实战需求、便捷高效的警务培训管理平台。

为管理员提供考试、课程、列车、分类、仪表盘、角色等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 适用角色

- **民警**　通过微信小程序进行在线学习、参加培训、考核测评、查看个人数据。
- **管理员**　通过Web后台管理课程、培训、考核、数据统计等平台运营工作。
- 角色名称、角色标识、状态、备注、操作。
- 分配菜单权限（树形菜单勾选）。

#### 核心功能

**系统特点**

- **双端协同**　微信小程序（民警端）+ Web管理后台（管理员端），满足不同角色需求。
- **数据可视化**　管理员可通过ECharts图表直观了解平台运营状况。

左侧为品牌展示区域，包含警徽图标、系统名称"警务培训管理平台"和系统简介。

用户ID、用户名、真实姓名、警号、所属单位、警种、手机号、状态、创建时间、操作。

用户姓名、课程标题、章节标题、学习进度(%)、学习时长、状态（学习中/已完成）、更新时间。

删除操作有确认弹窗（Element Plus ElMessageBox.confirm / 小程序wx.showModal）。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

展示该模块的核心业务信息，字段与后端返回结构一致。

**界面设计原则**

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。
- **适配**　管理端最小宽度 1280px。小程序适配 iPhone 与主流安卓机型安全区。

- **民警开始考试**　系统检查是否已参加过，创建考试记录，返回试卷题目（不含答案）。

前端将Token存储在localStorage中（管理后台）或wx.setStorageSync（小程序）。

将解析后的用户信息（userId、username、roleId）存入request属性，供Controller使用。

前端代理配置（Vite proxy），开发环境下将/api请求转发至后端。

#### 业务流程与规则

民警登录 → 浏览/搜索课程 → 查看课程详情 → 选择章节学习（视频/资料） → 系统自动记录学习进度 → 完成课程学习。

管理员创建培训计划 → 发布培训通知 → 民警查看并报名 → 管理员审核报名 → 培训当天民警签到打卡 → 管理员查看签到与出勤统计。

管理员维护题库 → 创建试卷组卷 → 发布考试 → 民警在线答题 → 系统自动评分 → 民警查看成绩 → 管理员统计分析成绩。

系统自动采集学习/培训/考核数据 → 管理员进入数据统计模块 → 查看可视化图表 → 导出报表。

#### 系统设计

**技术栈**

- **前端（民警端）**　微信小程序原生框架。
- **前端（管理员端）**　Web管理后台（Vue等）。

- **微信小程序原生框架**　基础开发框架，使用WXML+WXSS+JS。

## 界面截图

[![小程序登录页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-247/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-247/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-247/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-247/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-247/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-247/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-247/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-247/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-247/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-247/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-247/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-247/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-247/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-247/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-247/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-247/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-247/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-247/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-247/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-247/10.jpg)

图片来自项目原始截图、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-247」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
