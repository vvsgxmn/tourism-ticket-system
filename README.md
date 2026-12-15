# 基于SpringBoot+Vue的旅游购票系统

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款面向文旅景区服务与线上票务运营场景的旅游购票管理平台，针对传统景区资讯分散、线下排队购票效率低、攻略与周边住宿信息割裂等痛点，将景区分类展示、多票型在线预订、支付宝支付结算、旅游攻略分享以及周边住宿推荐整合于统一前后端分离工程中，构建“信息检索—门票预订—攻略互动—运营监管”的完整业务闭环。

系统采用 Spring Boot + Vue3 前后端分离架构，结合 Spring Security 与 JWT 实现用户端与管理后台的角色隔离与接口鉴权；内置门票库存校验、订单支付状态流转、智能关键词检索、富文本图文攻略编辑及评论点赞收藏等核心机制，后台提供运营数据看板与系统监控能力，适合作为毕业设计、课程设计与文旅电商信息化实践参考。

## 主要功能模块

- **用户认证与个人中心**：支持游客注册、账号登录及基于 Spring Security 与 JWT 的无状态权限校验，个人中心集中管理资料、我的订单、我的收藏与我的攻略
- **首页门户与智能检索**：提供轮播图展示、景点分类导航、热门景点推荐及全局智能搜索功能，支持按关键词快速检索景区、门票与攻略内容
- **景区分类与景点浏览**：支持景区多级分类维护与按分类筛选浏览，用户可查看景区图文详情、票价信息并进行景点收藏或取消收藏操作
- **门票预订与在线支付**：支持同一景区多票型配置与库存管理，提供门票在线下单、支付宝沙箱支付回调及订单状态流转与退改核销全流程
- **旅游攻略富文本创作**：集成 WangEditor 富文本编辑器支持用户在线编写与发布图文攻略，提供攻略列表浏览、详情阅读、个人攻略管理及内容维护
- **周边住宿与评分评价**：提供景区周边住宿房源展示及按类型、价格、评分的多条件筛选查询，支持住宿详情浏览及住客真实评价提交与管理
- **互动评论与收藏体系**：支持针对景点、攻略及住宿开展评论互动与评论点赞，同时提供统一的攻略与景区收藏夹管理及后台评论审核治理
- **后台运营看板与监控**：管理员后台集成数据统计仪表盘与系统监控能力，实时呈现订单交易、用户活跃、景区热度等核心指标并支持文件资源管理

## 技术架构

- **后端**：Spring Boot 2.7.18 + MyBatis-Plus + Spring Security + JWT + Lombok + Hutool
- **前端**：Vue 3 + Vue Router + Pinia + Element Plus + Axios + WangEditor
- **数据库**：MySQL 8.0

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/tourism-ticket-system/01-%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png" alt="01-登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/tourism-ticket-system/02-%E9%A6%96%E9%A1%B5.png" alt="02-首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/tourism-ticket-system/03-%E6%99%AF%E7%82%B9%E5%88%97%E8%A1%A8.png" alt="03-景点列表" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/tourism-ticket-system/04-%E9%97%A8%E7%A5%A8%E9%A2%84%E8%AE%A2.png" alt="04-门票预订" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/tourism-ticket-system/05-%E6%94%BB%E7%95%A5%E5%88%97%E8%A1%A8.png" alt="05-攻略列表" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/tourism-ticket-system/06-%E5%91%A8%E8%BE%B9%E4%BD%8F%E5%AE%BF.png" alt="06-周边住宿" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/tourism-ticket-system/07-%E7%AE%A1%E7%90%86%E5%90%8E%E5%8F%B0%E9%A6%96%E9%A1%B5.png" alt="07-管理后台首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/tourism-ticket-system/08-%E8%AE%A2%E5%8D%95%E7%AE%A1%E7%90%86.png" alt="08-订单管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/tourism-ticket-system/%E8%AE%BA%E6%96%87%E5%9B%BE1.png" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/tourism-ticket-system/%E8%AE%BA%E6%96%87%E5%9B%BE2.png" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/tourism-ticket-system/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png" alt="UML图列表" width="600" />

<!-- screenshots-end -->

---

## 接毕业设计和论文

### 作者微信：vvsgxmn  (支持修改、 部署调试、 支持代做毕设)

### 接网站建设、小程序

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 都可以做

### 购买地址：[https://www.vvxx.love](https://www.vvxx.love)（vv毕设网）

### 支持 **一键生成 UML 图**：上传项目压缩包即可自动产出功能模块图、用例图、流程图、E-R 图、时序图等全套毕设图表。

### 提供 **免费配套软件下载 + 安装说明 + 部署教程**

![vv毕设网 - 一键画图](https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/uml-draw.png)

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/image-20260825133349317.png" alt="image-20260825133349317" />

⚠️ Bug添加微信**免费修复**，免费修复。其他平台的私信一律不管（微信方便发送文件）
