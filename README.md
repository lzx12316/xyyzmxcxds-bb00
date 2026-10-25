# 小演员招募小程序的设计与开发33d98

> 🎓 **计算机毕业设计 · 小演员招募小程序的设计与开发33d98**
>
> 本仓库只放**项目介绍 + 运行截图**（截图是站点带水印的原图，存在仓库 `images/` 里）。
>
> 👉 **完整可运行源码 / 数据库脚本 / 部署文档：[点我获取](https://geekcode.top/archives/%E5%B0%8F%E6%BC%94%E5%91%98%E6%8B%9B%E5%8B%9F%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%BC%80%E5%8F%9133d98?utm_source=github)**
>
> 💬 咨询微信：**ir9372**　|　🌐 更多项目：[极客代码 geekcode.top](https://geekcode.top/?utm_source=github)
>
> 📌 项目详情页：<https://geekcode.top/archives/%E5%B0%8F%E6%BC%94%E5%91%98%E6%8B%9B%E5%8B%9F%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%BC%80%E5%8F%9133d98?utm_source=github>


<table><td width="230" align="center"><a href="https://geekcode.top/?utm_source=github"><img src="images/25.jpg" alt="微信名片" width="220"></a><br><b>扫码加微信 ir9372</b></td><td valign="middle">📦 源码 = 项目介绍 + 全部运行截图 + 数据库 + 部署文档<br>👉 点上方任意截图，直接跳到 <b>极客代码 geekcode.top</b> 详情页</td></table>

---

<h1>小演员招募小程序的设计与开发_33d98</h1>
<h2>项目概述</h2>
<p>本项目旨在开发一套基于微信小程序与 Java 后端的小演员招募管理系统，解决传统演艺招募信息分散、沟通效率低及身份验证困难的问题。系统核心功能涵盖小明星展示、通告发布、在线报名、消息交互及钱包管理等模块。适用人群包括寻求演出机会的儿童家长（用户端）、发布招募信息的商家或剧组（管理端）以及平台管理员。技术架构采用前后端分离模式，前端使用微信小程序原生框架结合 Vue 理念构建，后端基于 Spring Boot 框架，集成 MyBatis-Plus 进行数据持久化，并利用 Shiro 实现权限控制。通过 RESTful API 实现小程序与后台的高效交互，确保数据的实时性与安全性。</p>
<h2>技术架构</h2>
<p>本项目采用经典的前后端分离架构设计，具体技术选型如下：</p>
<h3>1. 后端架构</h3>
<ul>
<li><strong>核心框架</strong>：使用 Spring Boot 作为基础框架，简化配置并快速启动 Web 服务。</li>
<li><strong>持久层</strong>：采用 MyBatis-Plus 增强 MyBatis 的功能，提供通用的 CRUD 操作接口，提高开发效率；数据库连接池使用 spring-boot-starter-jdbc。</li>
<li><strong>安全框架</strong>：集成 Apache Shiro (shiro-spring) 进行身份认证和授权管理，保障接口访问安全。</li>
<li><strong>数据库</strong>：使用 MySQL 存储业务数据，包括用户信息、通告详情、报名记录等。</li>
<li><strong>其他依赖</strong>：引入 commons-lang3 处理通用工具类，validation-api 进行参数校验，protobuf-java 用于高效的数据序列化传输。</li>
</ul>
<h3>2. 前端架构</h3>
<ul>
<li><strong>微信小程序端</strong>：面向普通用户和管理员提供移动端入口，通过 <code>wx.request</code> 调用后端 REST API。界面包含首页、个人中心、报名列表、消息中心等页面。</li>
<li><strong>Web 管理后台</strong>：面向超级管理员，提供可视化的数据管理界面。基于路由 <code>/xiaoyanyuan</code>, <code>/tonggao</code> 等路径实现模块化导航。</li>
</ul>
<h3>3. 交互方式</h3>
<p>前后端通过 HTTP/HTTPS 协议进行通信，遵循 RESTful API 设计规范。小程序端发送 JSON 格式请求，后端 Controller 层接收并处理后返回统一格式的 JSON 响应数据。</p>
<p><a href="https://geekcode.top/archives/%E5%B0%8F%E6%BC%94%E5%91%98%E6%8B%9B%E5%8B%9F%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%BC%80%E5%8F%9133d98?utm_source=github" title="查看完整源码"><img src="images/01.jpg" alt="架构图"></a></p>
<h2>功能模块</h2>
<p>根据代码上下文中的 Controller 列表及截图功能，系统主要划分为小程序用户端功能和 Web 后台管理功能。</p>
<h3>1. 微信小程序端功能</h3>
<p>小程序端主要服务于普通用户（家长/演员）及部分具有管理权限的用户。</p>
<ul>
<li><p><strong>基础功能模块</strong></p>
</li>
<li><p><strong>登录与注册</strong>：支持用户账号注册与登录，获取个人信息。</p>
</li>
<li><p><strong>个人中心</strong>：查看和编辑个人信息，管理“我的”页面内容。</p>
</li>
<li><p><strong>钱包管理</strong>：查看余额及交易记录（对应 <code>QianbaoController</code>）。</p>
</li>
<li><p><strong>业务核心模块</strong></p>
</li>
<li><p><strong>小明星展示</strong>：浏览平台推荐的小演员资料及作品展示（对应 <code>XiaomingxingzhanshiController</code>）。</p>
</li>
<li><p><strong>通告浏览</strong>：查看最新的演员招募通告信息（对应 <code>TonggaoController</code>）。</p>
</li>
<li><p><strong>我要报名</strong>：用户针对特定通告提交报名信息，查看自己的报名状态（对应 <code>WoyaobaomingController</code>, <code>BaomingzhuangtaiController</code>）。</p>
</li>
<li><p><strong>消息中心</strong>：接收系统通知或与商家的往来消息，并进行回复互动（对应 <code>XiaoxiController</code>, <code>Xiaoxihuifu</code> 相关逻辑）。</p>
</li>
<li><p><strong>管理辅助模块（小程序内嵌）</strong></p>
</li>
<li><p>部分截图显示小程序中存在“管理端”视图，允许特定角色在移动端查看小演员列表、商家列表、通告状态及报名状态审核。</p>
</li>
</ul>
<h3>2. Web 后台管理端功能</h3>
<p>Web 后台主要供超级管理员使用，进行全面的数据维护与系统配置。</p>
<ul>
<li><p><strong>系统配置与管理</strong></p>
</li>
<li><p><strong>系统配置</strong>：修改全局参数配置（对应 <code>ConfigController</code>）。</p>
</li>
<li><p><strong>文件管理</strong>：上传与管理静态资源文件（对应 <code>FileController</code>）。</p>
</li>
<li><p><strong>用户管理</strong>：管理平台所有注册用户及管理员账户（对应 <code>UsersController</code>）。</p>
</li>
<li><p><strong>业务数据管理</strong></p>
</li>
<li><p><strong>小演员管理</strong>：录入、编辑、删除小演员档案信息（路由 <code>/xiaoyanyuan</code>）。</p>
</li>
<li><p><strong>小明星展示管理</strong>：配置首页或专栏展示的明星演员内容（路由 <code>/xiaomingxingzhanshi</code>）。</p>
</li>
<li><p><strong>通告管理</strong>：发布、修改、下架招募通告（路由 <code>/tonggao</code>）。</p>
</li>
<li><p><strong>状态管理</strong>：审核和管理通告状态（<code>/tonggaozhuangtai</code>）及报名状态（<code>/baomingzhuangtai</code>），如通过、拒绝等。</p>
</li>
<li><p><strong>商家管理</strong>：维护入驻商家或剧组的信息（路由 <code>/shangjia</code>）。</p>
</li>
<li><p><strong>佣金管理</strong>：查看和处理支付相关的佣金数据（路由 <code>/zhifuyongjin</code>）。</p>
</li>
<li><p><strong>消息回复管理</strong>：监控并回复用户咨询消息（路由 <code>/xiaoxihuifu</code>）。</p>
</li>
</ul>
<h2>用户角色与权限</h2>
<p>系统基于 Shiro 框架实现角色权限控制，主要包含以下两类角色：</p>
<h3>1. 普通用户（小程序端）</h3>
<ul>
<li><strong>定义</strong>：注册并通过认证的家长或小演员代表。</li>
<li><strong>权限范围</strong>：</li>
<li><strong>查看</strong>：浏览小明星展示、公开通告、个人消息。</li>
<li><strong>操作</strong>：注册/登录、修改个人信息、发起报名申请、回复消息、查看钱包余额。</li>
<li><strong>限制</strong>：无法进入 Web 后台，无法直接修改系统配置或删除他人数据。</li>
</ul>
<h3>2. 管理员（Web 后台 &amp; 小程序管理视图）</h3>
<ul>
<li><strong>定义</strong>：拥有最高权限的平台运营人员。</li>
<li><strong>权限范围</strong>：</li>
<li><strong>Web 后台全权访问</strong>：可访问所有路由 (<code>/xiaoyanyuan</code>, <code>/config</code>, <code>/shangjia</code> 等)，执行增删改查操作。</li>
<li><strong>数据审核</strong>：审批小演员资质、确认通告发布状态、处理报名结果。</li>
<li><strong>用户管理</strong>：重置密码、封禁违规用户、管理商家账户。</li>
<li><strong>财务查看</strong>：查看佣金流水及钱包整体状况。</li>
<li><strong>小程序管理端权限</strong>：在小程序中切换至管理视角，查看小演员列表、商家列表及状态审核面板，便于移动办公。</li>
</ul>
<h2>项目特色与创新点</h2>
<ol>
<li><strong>多端协同管理</strong>：创新性地实现了“Web 后台深度管理 + 小程序轻量级审核”的双模态管理方案。管理员既可在 PC 端进行复杂的数据配置，也可通过小程序的管理端视图随时随地查看通告状态和报名情况，提升了运营灵活性。</li>
<li><strong>闭环业务流程</strong>：构建了从“小明星展示吸引关注”到“通告发布”，再到“用户在线报名”、“状态审核”及“消息互动”的完整业务闭环。特别是将“钱包”与“佣金”模块纳入系统，为未来可能的商业变现或打赏机制预留了技术基础。</li>
<li><strong>状态可视化管控</strong>：专门设计了 <code>Baomingzhuangtai</code>（报名状态）和 <code>Tonggaozhuangtai</code>（通告状态）两个独立的状态管理模块，使得招募过程中的每一个环节（如待审核、已通过、已拒绝、已过期）都有明确的数据支撑，提高了信息透明度。</li>
<li><strong>轻量化技术栈</strong>：选用 MyBatis-Plus 替代传统 MyBatis，大幅减少了 XML 配置文件和样板代码，配合 Spring Boot 的快速开发特性，显著降低了系统的维护成本，适合中小型创业团队快速迭代。</li>
</ol>
<h2>部署环境</h2>
<p>运行本项目需要以下软件环境支持：</p>
<ul>
<li><strong>Java 运行环境</strong>：JDK 1.8 或更高版本（建议 JDK 8 LTS）。</li>
<li><strong>数据库</strong>：MySQL 5.7 或 8.0+，需安装并配置好用户名密码，初始化数据库表结构。</li>
<li><strong>构建工具</strong>：Maven 3.6+，用于下载依赖包及打包 Spring Boot 应用。</li>
<li><strong>服务器容器</strong>：内置 Tomcat（由 Spring Boot 自动加载），无需单独安装外部 Tomcat；生产环境建议使用 Nginx 进行反向代理。</li>
<li><strong>前端开发工具</strong>：微信开发者工具（WeChat DevTools），用于编译、调试和预览微信小程序代码。</li>
<li><strong>Node.js</strong>：虽然后端不直接依赖 Node.js，但若小程序前端涉及 npm 包管理或自动化构建脚本，建议安装 Node.js v14+。</li>
<li><strong>操作系统</strong>：Windows 10/11, macOS, 或 Linux (CentOS/Ubuntu)。</li>
</ul>
<h2>五、技术特性</h2>
<ul>
<li>前后端集成部署，前端资源打包至后端 static 目录</li>
<li>使用 MyBatis-Plus 简化数据访问层开发</li>
<li>集成 Shiro 权限框架实现角色权限控制</li>
</ul>
<h2>六、功能模块截图</h2>
<h3>微信小程序用户端</h3>
<div>
<figure><a href="https://geekcode.top/archives/%E5%B0%8F%E6%BC%94%E5%91%98%E6%8B%9B%E5%8B%9F%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%BC%80%E5%8F%9133d98?utm_source=github" title="查看完整源码"><img src="images/02.jpg" alt="小程序-登录"></a><figcaption>小程序-登录</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%B0%8F%E6%BC%94%E5%91%98%E6%8B%9B%E5%8B%9F%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%BC%80%E5%8F%9133d98?utm_source=github" title="查看完整源码"><img src="images/03.jpg" alt="小程序-个人信息"></a><figcaption>小程序-个人信息</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%B0%8F%E6%BC%94%E5%91%98%E6%8B%9B%E5%8B%9F%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%BC%80%E5%8F%9133d98?utm_source=github" title="查看完整源码"><img src="images/04.jpg" alt="小程序-钱包列表"></a><figcaption>小程序-钱包列表</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%B0%8F%E6%BC%94%E5%91%98%E6%8B%9B%E5%8B%9F%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%BC%80%E5%8F%9133d98?utm_source=github" title="查看完整源码"><img src="images/05.jpg" alt="小程序-首页"></a><figcaption>小程序-首页</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%B0%8F%E6%BC%94%E5%91%98%E6%8B%9B%E5%8B%9F%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%BC%80%E5%8F%9133d98?utm_source=github" title="查看完整源码"><img src="images/06.jpg" alt="小程序-通告"></a><figcaption>小程序-通告</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%B0%8F%E6%BC%94%E5%91%98%E6%8B%9B%E5%8B%9F%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%BC%80%E5%8F%9133d98?utm_source=github" title="查看完整源码"><img src="images/07.jpg" alt="小程序-我的"></a><figcaption>小程序-我的</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%B0%8F%E6%BC%94%E5%91%98%E6%8B%9B%E5%8B%9F%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%BC%80%E5%8F%9133d98?utm_source=github" title="查看完整源码"><img src="images/08.jpg" alt="小程序-我要报名列表"></a><figcaption>小程序-我要报名列表</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%B0%8F%E6%BC%94%E5%91%98%E6%8B%9B%E5%8B%9F%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%BC%80%E5%8F%9133d98?utm_source=github" title="查看完整源码"><img src="images/09.jpg" alt="小程序-消息回复列表"></a><figcaption>小程序-消息回复列表</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%B0%8F%E6%BC%94%E5%91%98%E6%8B%9B%E5%8B%9F%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%BC%80%E5%8F%9133d98?utm_source=github" title="查看完整源码"><img src="images/10.jpg" alt="小程序-消息列表"></a><figcaption>小程序-消息列表</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%B0%8F%E6%BC%94%E5%91%98%E6%8B%9B%E5%8B%9F%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%BC%80%E5%8F%9133d98?utm_source=github" title="查看完整源码"><img src="images/11.jpg" alt="小程序-小明星展示"></a><figcaption>小程序-小明星展示</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%B0%8F%E6%BC%94%E5%91%98%E6%8B%9B%E5%8B%9F%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%BC%80%E5%8F%9133d98?utm_source=github" title="查看完整源码"><img src="images/12.jpg" alt="小程序-注册"></a><figcaption>小程序-注册</figcaption></figure>
</div>
<h3>微信小程序管理端</h3>
<div>
<figure><a href="https://geekcode.top/archives/%E5%B0%8F%E6%BC%94%E5%91%98%E6%8B%9B%E5%8B%9F%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%BC%80%E5%8F%9133d98?utm_source=github" title="查看完整源码"><img src="images/13.jpg" alt="小程序-管理端-报名状态列表"></a><figcaption>小程序-管理端-报名状态列表</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%B0%8F%E6%BC%94%E5%91%98%E6%8B%9B%E5%8B%9F%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%BC%80%E5%8F%9133d98?utm_source=github" title="查看完整源码"><img src="images/14.jpg" alt="小程序-管理端-商家列表"></a><figcaption>小程序-管理端-商家列表</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%B0%8F%E6%BC%94%E5%91%98%E6%8B%9B%E5%8B%9F%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%BC%80%E5%8F%9133d98?utm_source=github" title="查看完整源码"><img src="images/15.jpg" alt="小程序-管理端-通告状态列表"></a><figcaption>小程序-管理端-通告状态列表</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%B0%8F%E6%BC%94%E5%91%98%E6%8B%9B%E5%8B%9F%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%BC%80%E5%8F%9133d98?utm_source=github" title="查看完整源码"><img src="images/16.jpg" alt="小程序-管理端-小演员列表"></a><figcaption>小程序-管理端-小演员列表</figcaption></figure>
</div>
<h3>后台管理端</h3>
<h4>后台-报名状态</h4>
<p><a href="https://geekcode.top/archives/%E5%B0%8F%E6%BC%94%E5%91%98%E6%8B%9B%E5%8B%9F%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%BC%80%E5%8F%9133d98?utm_source=github" title="查看完整源码"><img src="images/17.jpg" alt="后台-报名状态"></a></p>
<h4>后台-登录页</h4>
<p><a href="https://geekcode.top/archives/%E5%B0%8F%E6%BC%94%E5%91%98%E6%8B%9B%E5%8B%9F%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%BC%80%E5%8F%9133d98?utm_source=github" title="查看完整源码"><img src="images/18.jpg" alt="后台-登录页"></a></p>
<h4>后台首页</h4>
<p><a href="https://geekcode.top/archives/%E5%B0%8F%E6%BC%94%E5%91%98%E6%8B%9B%E5%8B%9F%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%BC%80%E5%8F%9133d98?utm_source=github" title="查看完整源码"><img src="images/19.jpg" alt="后台首页"></a></p>
<h4>后台-通告</h4>
<p><a href="https://geekcode.top/archives/%E5%B0%8F%E6%BC%94%E5%91%98%E6%8B%9B%E5%8B%9F%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%BC%80%E5%8F%9133d98?utm_source=github" title="查看完整源码"><img src="images/20.jpg" alt="后台-通告"></a></p>
<h4>后台-通告状态</h4>
<p><a href="https://geekcode.top/archives/%E5%B0%8F%E6%BC%94%E5%91%98%E6%8B%9B%E5%8B%9F%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%BC%80%E5%8F%9133d98?utm_source=github" title="查看完整源码"><img src="images/21.jpg" alt="后台-通告状态"></a></p>
<h4>后台-消息回复</h4>
<p><a href="https://geekcode.top/archives/%E5%B0%8F%E6%BC%94%E5%91%98%E6%8B%9B%E5%8B%9F%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%BC%80%E5%8F%9133d98?utm_source=github" title="查看完整源码"><img src="images/22.jpg" alt="后台-消息回复"></a></p>
<h4>后台-小明星展示</h4>
<p><a href="https://geekcode.top/archives/%E5%B0%8F%E6%BC%94%E5%91%98%E6%8B%9B%E5%8B%9F%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%BC%80%E5%8F%9133d98?utm_source=github" title="查看完整源码"><img src="images/23.jpg" alt="后台-小明星展示"></a></p>
<h4>后台-小演员</h4>
<p><a href="https://geekcode.top/archives/%E5%B0%8F%E6%BC%94%E5%91%98%E6%8B%9B%E5%8B%9F%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%BC%80%E5%8F%9133d98?utm_source=github" title="查看完整源码"><img src="images/24.jpg" alt="后台-小演员"></a></p>

---

## 获取完整源码

| 项目 | 说明 |
| --- | --- |
| 项目名 | 小演员招募小程序的设计与开发33d98 |
| 运行截图 | 本文 24 张（站点带水印原图，仓库 `images/` 目录） |
| 完整源码 | [https://geekcode.top/archives/%E5%B0%8F%E6%BC%94%E5%91%98%E6%8B%9B%E5%8B%9F%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%BC%80%E5%8F%9133d98?utm_source=github](https://geekcode.top/archives/%E5%B0%8F%E6%BC%94%E5%91%98%E6%8B%9B%E5%8B%9F%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%BC%80%E5%8F%9133d98?utm_source=github) |
| 咨询微信 | **ir9372**（备注：jingpin-yuanma） |
| 更多项目 | [极客代码 geekcode.top](https://geekcode.top/?utm_source=github) |

> 需要源码、部署、改配置、跑不起来等问题，加微信 ir9372 沟通，说明项目名即可。
