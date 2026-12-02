# 架构图：部署视图与 WCM 模拟实例

三张可编辑的 Excalidraw 图，围绕同一个场景：一个官网类站点从访客到后端的部署结构，以及 WCM（网站内容管理）在其中的位置。

## 图的清单

| 文件 | 画的是什么 |
|---|---|
| [deploy-view-overview.excalidraw](diagrams/deploy-view-overview.excalidraw) | 总览：公网和内网流量怎么经 DMZ、统一网关进入两个部署单元（APPID-A、APPID-B），WCM、网关、微服务、数据库各在哪 |
| [deploy-view-detail-appid-a.excalidraw](diagrams/deploy-view-detail-appid-a.excalidraw) | 详图：单个部署单元内部，从可用区、节点、容器到数据库主备的映射 |
| [wcm-sim-instance.excalidraw](diagrams/wcm-sim-instance.excalidraw) | WCM 模拟实例：一次页面访问、一次接口请求、一次内容发布分别经过谁；WCM 管什么、不管什么 |

## 怎么看

- 在 [excalidraw.com](https://excalidraw.com) 里选「打开」，选任意一个 `.excalidraw` 文件即可查看和编辑。
- 也可以在 VS Code / ZCode 里装 Excalidraw 插件直接打开。

## 说明

- 部署视图来自一次口述的内部部署，已做脱敏：域名、应用编号、站名、微服务名均为示例，端口、版本号、实例数、分流比例都是示意，不代表任何真实环境。
- WCM 模拟实例图对应一个在本机运行的小型模拟环境，代码不在本仓库。
