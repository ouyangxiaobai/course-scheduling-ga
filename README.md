# 培训机构课程编排与课表管理系统

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/46558) · [GitHub](https://github.com/ouyangxiaobai/course-scheduling-ga) · [Gitee](https://gitee.com/asdfasdasdfe/course-scheduling-ga)

排课工程以班级、教室、课程与教学任务为基础。ClassTaskController 负责排课任务，CoursePlanController 对应课表结果，可结合资源约束检查排课冲突。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 排课平台首页

![排课平台首页](docs/1.png)

### 管理登录

![管理登录](docs/2.png)

### 排课统计

![排课统计](docs/3.png)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 19 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE db_course_arrangement CHARACTER SET utf8mb4;
USE db_course_arrangement;
SOURCE schema.sql;
~~~

## 部署应用

在 [开发配置](src/main/resources/application-dev.yml) 填写 MySQL 连接，对象存储功能需设置 OSS_ENDPOINT、OSS_ACCESS_KEY_ID、OSS_ACCESS_KEY_SECRET 和 OSS_BUCKET。使用 JDK 8、Maven 启动 com.lyk.coursearrange.CoursearrangeApplication，端口 8080。在 [前端](client/package.json) 目录执行 `npm install` 和 `npm run dev`。 新增账号的固定初始口令已改为随机值，登录测试前需在本地配置密码发放流程。

请勿将本机数据库口令提交到仓库。

## 功能检查

录入两个班级、一名教师和两间教室，创建课程任务并执行排课。检查同一教师和同一教室是否在同一时段重复出现。

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
