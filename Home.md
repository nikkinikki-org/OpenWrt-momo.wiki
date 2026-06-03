# Momo

## [❓常见问题](FAQ)

## [📃更新日志](Changelog)

## 🖥️界面预览

<details>
  <summary>插件配置</summary>
  <img src="https://github.com/user-attachments/assets/e9e95a80-f260-45f5-9298-545e77f02a44">
</details>
<details>
  <summary>配置文件</summary>
  <img src="https://github.com/user-attachments/assets/9f227425-534d-48c0-a6ca-8fa14c4b936d">
</details>
<details>
  <summary>代理配置</summary>
  <img src="https://github.com/user-attachments/assets/e03c47d4-b9ab-4b4e-8066-4c02c84ae567">
</details>
<details>
  <summary>编辑器</summary>
  <img src="https://github.com/user-attachments/assets/7dce4256-d5ed-4b1c-982a-7db1d48f31c1">
</details>
<details>
  <summary>日志</summary>
  <img src="https://github.com/user-attachments/assets/b93623e9-9465-4292-90f9-d09492c7e25f">
</details>

## ⚙️界面介绍

### 插件配置

#### 状态

此节用于展示插件的状态，还包括功能按钮。

#### 插件配置

- 启用: 是否启用插件。
- 选择配置文件：选择要使用的配置文件，可选择文件或订阅。
- 启动延迟：开机后首次启动插件前的延迟，单位为秒，空或0代表不延迟。
- 定时重启&Cron 表达式：定时重启服务，将重新启动核心。
- 检查配置文件：是否在启动核心前检查配置文件。
- 快速重载：是否启用快速重载（[说明](#关于快速重载的说明)）。
- 仅核心：是否仅运行核心，启用时将禁用代理，仅启动核心。

#### procd 配置

##### 全局配置

- 快速重载：是否启用快速重载（[说明](#关于快速重载的说明)）。

##### 资源限制配置

- 地址空间/堆/栈大小软/硬限制：不同类型的内存大小限制。
- 打开文件数量软/硬限制：字面意思，如遇到核心日志内出现 `Too many open files` 错误，可适当调整，增大此参数。

##### 环境变量配置

- GOMAXPROCS：Go 二进制支持的环境变量，用于限制进程数量。
- GOMEMLIMIT：Go 二进制支持的环境变量，用于限制内存大小。

### 配置文件

#### 配置文件

用于上传/下载/删除配置文件。

#### 订阅

用于配置/管理/查看订阅

- 订阅名称：订阅的名称，不可重复。
- 订阅链接：订阅的链接地址。
- 用户代理（UA）：下载订阅时使用的用户代理（UA），可手动填写。
- 优先：优先使用远程/本地，用于控制启动时是否重新下载订阅；选择远程时，每次都会下载；选择本地时，除非本地文件不存在，否则将不会下载，每次都使用本地文件。
- 更新：手动更新订阅。
- 已使用/总量/到期时间：订阅信息，由远端提供。
- 更新时间：上次更新订阅的时间。

#### 订阅说明

1. 本地文件是指从订阅链接下载后缓存到本地的文件，不是指上传的配置文件。
2. 更新按钮仅更新本地文件，不会自动重载/重启，如果需要重载/重启，请手动点击重载/重启服务按钮。
3. 如果订阅下载失败，将尝试使用本地文件，如果本地文件不存在，则启动失败。

#### 插件与配置文件的交互

插件约定了TAG，默认的约定TAG如下：

|                   | TAG                | 模块        | 类型     | 所需参数       | uci 配置项                       |
| ----------------- | ------------------ | ----------- | -------- | -------------- | -------------------------------- |
| Redirect          | redirect-in        | inbounds    | redirect | listen_port    | momo.core.redirect_inbound_tag   |
| TPROXY            | tproxy-in          | inbounds    | tproxy   | listen_port    | momo.core.tproxy_inbound_tag     |
| TUN               | tun-in             | inbounds    | tun      | interface_name | momo.core.tun_inbound_tag        |
| DNS 劫持          | dns-in             | inbounds    | direct   | listen_port    | momo.core.dns_inbound_tag        |
| Fake-IP Ping 劫持 | fake-ip-dns-server | dns.servers | fake-ip  |                | momo.core.fake_ip_dns_server_tag |

- 在配置文件中添加对应的`inbound`和/或`dns.server`，后续插件通过TAG和类型，读取所需参数，用于防火墙规则生成。
- 当启用了`Fake-IP Ping 劫持`且未找到`Fake-IP`的`dns.server`时，`Fake-IP Ping 劫持`会失效，但不会影响正常启动。
- 插件的面板功能依赖`clash_api`，如未配置则面板相关功能将无法使用。
- 如需修改约定的TAG的值，可以通过uci命令进行修改（`uci set "uci 配置项"="新的TAG" && uci commit momo`）。

### 代理配置

此标签用于配置插件的代理行为。

#### 代理配置

- 启用：是否启用代理。
- TCP/UDP 代理模式：设置 TCP/UDP 代理模式，TCP 可选 Redirect/TPROXY/TUN，UDP 可选 TPROXY/TUN。
- IPv4/IPv6 DNS 劫持：是否启用 IPv4/IPv6 DNS 劫持。
- IPv4/IPv6 代理：是否启用 IPv4/IPv6 代理。
- Fake-IP Ping 劫持：是否启用 Fake-IP Ping 劫持。

#### 路由器代理

- 启用：是否启用路由器代理，启用后，路由器本身的流量将被代理。
- 访问控制：依据路由器流量的用户/用户组/控制组进行访问控制。

#### 局域网代理

- 启用：是否启用局域网代理，启用后，来自局域网的流量将被代理。
- 入站接口：用于配置局域网入站接口。
- 访问控制：依据局域网流量的IP/IP6/MAC进行访问控制。

#### 访问控制

- 启用：是否启用规则。
- DNS：是否劫持匹配规则的 DNS 请求。
- 代理：是否代理匹配规则的流量。
- 其它：用于匹配流量。

#### 访问控制说明

1. 行内不同的列之间取`或`。
2. 行内任一匹配项留空时，将忽略该匹配项。
3. 行内所有匹配项同时留空时，意味着忽略所有匹配项，也就是代表匹配任意流量。
4. 流量未匹配到任何规则时，将不被代理。
5. 访问控制未添加任何规则时，任何流量都将不被代理。

#### 访问控制示例及贴士

以局域网代理的访问控制举例（路由器代理的访问控制同理）

<details>
  <summary>代理所有</summary>
  <img src="https://github.com/user-attachments/assets/3264e94a-af19-42be-a86f-09a5fb533793">
</details>
<details>
  <summary>黑名单模式</summary>
  <img src="https://github.com/user-attachments/assets/18978c4b-5c59-4ad4-a931-9c9f2e40ef0f">
</details>
<details>
  <summary>白名单模式</summary>
  <img src="https://github.com/user-attachments/assets/ce911e07-077c-4aeb-94a6-3a36a57a14c9">
</details>

1. 假设使用"白名单模式"，可以配置多个白名单的规则，然后通过规则的启用与否，来控制某个或某几个客户端是否被代理。
2. 还可以同时配置"白名单模式"和"黑名单模式"的规则，通过切换规则的启用与否，来切换"模式"。

#### 绕过

- 绕过中国大陆 IP：是否绕过中国大陆 IP。
- 要代理的 TCP/UDP 目标端口：只代理目标端口在选中/填写的值范围内的流量。
- 绕过 DSCP：绕过指定 DSCP 的流量。

### 编辑器

- 可编辑上传的配置文件/订阅的本地文件/用于启动的配置文件。
- 保存按钮将仅保存文件内容。
- 保存并应用按钮将保存文件内容并重载服务。
- 强制应用按钮将保存文件内容并重启服务。

### 日志

- 配置日志的定时清空。
- 查看插件/核心的日志。
- 清空插件/核心的日志。
- 生成并下载调试日志。

## ⚠️注意事项

### 关于快速重载的说明

1. 修改插件配置会触发插件的重载，此时如果你的修改导致配置文件内容变化（包括但不限于切换配置文件、修改配置文件）则需重载/重启核心的，如开启快速重载，将通知核心重载配置，无需重启核心，如关闭快速重载，将会重启核心。
2. 如果修改的插件配置包含快速重载开关，将按照旧的值来触发上述逻辑。

### 关于DNS劫持的说明

1. 仅劫持IPv4或IPv6的DNS请求时，部分机器由于DNS查询策略，同时查询双栈DNS，如果没有被劫持的DNS先响应，会导致DNS污染/分流错误的的情况发生。因此，即使仅代理IPv4或IPv6流量时，也建议开启双栈DNS劫持，除非你能确保上述情况不会发生（例如完全禁用了IPv6，此时仅开启IPv4 DNS劫持不会出现上述问题）。
2. 请自行关闭`网络 -> DHCP/DNS -> DNS 重定向`这一选项，否则会导致DNS污染/分流错误的的情况发生。（如无此项请忽略）。

### 关于`路由器代理 -> 访问控制 -> 控制组`的说明

1. 默认情况下，系统会使用`cgroupv2`，`procd`会创建和管理各个init.d服务（需声明`USE_PROCD`且使用`procd`的api启动）的控制组。
2. 但当用户的固件编译时启用了`dockerd`的`DOCKER_CGROUP_OPTIONS`选项，系统将使用`cgroupv1`，此时`procd`中与`cgroupv2`相关的功能会失效，从而导致绕过资源控制组功能失效。
3. 可以通过重新挂载`cgroupv2`（需挂载到`/sys/fs/cgroup`）或卸载`cgroupfs-mount`来恢复此功能，但`docker`可能会受影响。
4. 如情况允许，推荐将`docker`迁移到其它机器，或者用`podman`来代替。

### 关于核心日志的说明

目前暂未实现定时/按大小清理核心日志的功能，建议启用定时重启或者设置更高的核心日志级别以确保核心日志不会过大。