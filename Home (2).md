Welcome to the v2ray-sspanel-v3-mod_Uim-plugin wiki!

## 项目状态

后端使用 [ss-panel-v3-mod_Uim](https://github.com/NimaQu/ss-panel-v3-mod_Uim) 的 webapi。

**目前支持：**

- 流量记录
- 在线人数
- 节点负载
- 在线 IP 上报
- 服务器是否在线
- 后端根据前端的设定自动调用 API 增加用户。

## 使用重点

1. HOST 务必填写没有被墙的地址。
2. 后端端口设置为 0 或为空，才会监听本地，不再是 443。
3. 付费版后端支持中转，但必须使用我自己维护的 [ss-panel-v3-mod_Uim](https://github.com/rico93/ss-panel-v3-mod_Uim)。

## 安装使用

安装前请注意先行查看 [作为 SS 后端](https://github.com/rico93/v2ray-sspanel-v3-mod_Uim-plugin/wiki/%5B配置%5D-作为-SS-后端) 或 [作为 V2Ray 后端](https://github.com/rico93/v2ray-sspanel-v3-mod_Uim-plugin/wiki/%5B配置%5D-作为-V2Ray-后端) 使用，在前端面板添加好节点之后再进行后端的安装。

[[推荐] docker-compose 安装后端](https://github.com/rico93/v2ray-sspanel-v3-mod_Uim-plugin/wiki/docker-compose-安装后端)

[普通安装后端](https://github.com/rico93/v2ray-sspanel-v3-mod_Uim-plugin/wiki/普通安装后端)