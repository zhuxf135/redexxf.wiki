 
__Scan Execution date:__   
__Scan Id:__   
__Scan Status:__ 

## Host Security
#### Vulnerability Risk


<details><summary><b>
  CVE-2024-53241</b></summary>
  Name: Linux kernel 安全漏洞(CVE-2024-53241)<p>
  Lables: 
  VulType: Linux软件漏洞<p>
  Level: 中<p>
  Describe: Linux kernel是美国Linux基金会的开源操作系统Linux所使用的内核。 Linux kernel存在安全漏洞，该漏洞源于x86/xen架构处理PV iret hypercall时错误地通过hypercall page进行调用。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectHost:
  
      HostName: xspl62w973w    HostIP: 10.31.203.177   InstanceId: ins-ke8npkbl
  
</details>

<details><summary><b>
  CVE-2024-53150</b></summary>
  Name: Linux kernel 安全漏洞(CVE-2024-53150)<p>
  Lables: 
  VulType: Linux软件漏洞<p>
  Level: 中<p>
  Describe: Linux kernel是美国Linux基金会的开源操作系统Linux所使用的内核。 Linux kernel存在安全漏洞，该漏洞源于存在越界读取。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectHost:
  
      HostName: xspl62w973w    HostIP: 10.31.203.177   InstanceId: ins-ke8npkbl
  
</details>

<details><summary><b>
  CVE-2023-51589</b></summary>
  Name: BlueZ 安全漏洞(CVE-2023-51589)<p>
  Lables: 
  VulType: Linux软件漏洞<p>
  Level: 中<p>
  Describe: BlueZ是一款使用C语言编写的蓝牙协议堆栈，它主要用于提供对核心蓝牙层和协议的支持。 BlueZ存在安全漏洞，该漏洞源于存在越界读取信息泄露漏洞，允许网络相邻攻击者通过蓝牙泄露敏感信息。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectHost:
  
      HostName: xspl62w973w    HostIP: 10.31.203.177   InstanceId: ins-ke8npkbl
  
</details>

<details><summary><b>
  CVE-2024-31449</b></summary>
  Name: Redis 缓冲区溢出漏洞（CVE-2024-31449）<p>
  Lables: 
  VulType: 应用漏洞<p>
  Level: 高<p>
  Describe: Redis是美国Redis公司的一套开源的使用ANSI C编写、支持网络、可基于内存亦可持久化的日志型、键值（Key-Value）存储数据库，并提供多种语言的API。 Redis存在安全漏洞。攻击者利用该漏洞使用特制的Lua脚本触发堆栈缓冲区溢出漏洞，从而远程执行代码。<p>
  DefenseSolution: 1. 官方已发布漏洞补丁及修复版本，请评估业务是否受影响后，酌情升级至安全版本。【备注】：建议您在升级前做好数据备份工作，避免出现意外。https://github.com/redis/redis/releases 2. 临时缓解方案：-	利用安全组设置Redis仅对可信地址开放。-	强制对Redis实例的所有访问使用凭据。-	设置用户权限，仅允许受信任的身份运行Lua脚本或任何其他潜在危险的命令。<p>
  EffectHost:
  
      HostName: xspl62w973w    HostIP: 10.31.203.177   InstanceId: ins-ke8npkbl
  
</details>

<details><summary><b>
  CNVD-2019-21763</b></summary>
  Name: Redis 4.x/5.x 远程命令执行漏洞（CNVD-2019-21763）<p>
  Lables: 
  VulType: 应用漏洞<p>
  Level: 高<p>
  Describe: 近日，Redis 被爆出Redis 4.x/5.x 版本存在主从同步命令执行漏洞，攻击者通过构造特定的请求实现漏洞利用，成功利用漏洞可在目标服务器上实现Getshell，风险较高。目前漏洞的利用方式已被公开。<p>
  DefenseSolution: 目前，Redis官方暂未发布修复补丁，临时缓解方案如下：1) 禁止外部访问Redis 服务端口；2) 禁止使用root权限启动Redis服务；3) 修改配置文件，限制访问Redis服务器的IP地址（bind 127.0.0.1或指定IP）4）添加权限验证<p>
  EffectHost:
  
      HostName: xspl62w973w    HostIP: 10.31.203.177   InstanceId: ins-ke8npkbl
  
</details>

<details><summary><b>
  CVE-2022-32158</b></summary>
  Name: Splunk 安全漏洞(CVE-2022-32158)<p>
  Lables: 
  VulType: 应用漏洞<p>
  Level: 严重<p>
  Describe: Splunk是美国Splunk公司的一套数据收集分析软件。该软件主要用于收集、索引和分析及其所产生的数据，包括所有IT系统和基础结构（物理、虚拟机和云）生成的数据。 Splunk Enterprise 9.0之前版本存在安全漏洞。攻击者利用该漏洞在订阅部署服务器的所有其他Universal Forwarder端点上执行任意代码。<p>
  DefenseSolution: 升级至官方最新版本，地址 https://www.splunk.com/安全版本：8.1.10.1、8.2.6.1 和 9.0 或更高版本<p>
  EffectHost:
  
      HostName: xspl62w973w    HostIP: 10.31.203.177   InstanceId: ins-ke8npkbl
  
</details>



#### Emergency Vulnerability Risk


<details><summary><b>
  CVE-2024-31449</b></summary>
  Name: Redis 缓冲区溢出漏洞（CVE-2024-31449）<p>
  Lables: 
  VulType: 应用漏洞<p>
  Level: 高<p>
  Describe: Redis是美国Redis公司的一套开源的使用ANSI C编写、支持网络、可基于内存亦可持久化的日志型、键值（Key-Value）存储数据库，并提供多种语言的API。 Redis存在安全漏洞。攻击者利用该漏洞使用特制的Lua脚本触发堆栈缓冲区溢出漏洞，从而远程执行代码。<p>
  DefenseSolution: 1. 官方已发布漏洞补丁及修复版本，请评估业务是否受影响后，酌情升级至安全版本。【备注】：建议您在升级前做好数据备份工作，避免出现意外。https://github.com/redis/redis/releases 2. 临时缓解方案：-	利用安全组设置Redis仅对可信地址开放。-	强制对Redis实例的所有访问使用凭据。-	设置用户权限，仅允许受信任的身份运行Lua脚本或任何其他潜在危险的命令。<p>
  EffectHost:
  
      HostName: xspl62w973w    HostIP: 10.31.203.177   InstanceId: ins-ke8npkbl
  
</details>

<details><summary><b>
  CNVD-2019-21763</b></summary>
  Name: Redis 4.x/5.x 远程命令执行漏洞（CNVD-2019-21763）<p>
  Lables: 
  VulType: 应用漏洞<p>
  Level: 高<p>
  Describe: 近日，Redis 被爆出Redis 4.x/5.x 版本存在主从同步命令执行漏洞，攻击者通过构造特定的请求实现漏洞利用，成功利用漏洞可在目标服务器上实现Getshell，风险较高。目前漏洞的利用方式已被公开。<p>
  DefenseSolution: 目前，Redis官方暂未发布修复补丁，临时缓解方案如下：1) 禁止外部访问Redis 服务端口；2) 禁止使用root权限启动Redis服务；3) 修改配置文件，限制访问Redis服务器的IP地址（bind 127.0.0.1或指定IP）4）添加权限验证<p>
  EffectHost:
  
      HostName: xspl62w973w    HostIP: 10.31.203.177   InstanceId: ins-ke8npkbl
  
</details>



## Container Security
#### Emergency Vulnerability Risk

  <p>No items found.<p>


#### System Vulnerability Risk


<details><summary><b>
  CVE-2024-23334</b></summary>
  Name: aiohttp 路径遍历漏洞 (CVE-2024-23334)<p>
  CategoryType: WEB<p>
  Level: <p>
  SubmitTime: 2024-02-27 23:54:47
  Describe: aiohttp是一个用于异步网络编程的Python库，支持客户端和服务器端的网络通信。在aiohttp构建的Web服务中存在路径遍历漏洞，漏洞源于配置aiohttp中的静态资源解析，使用了不安全的参数follow_symlinks，代码如routes.static("/static", static_dir, follow_symlinks=True)成功利用该漏洞可读取服务器上任意文件。<p>
  DefenseSolution: 目前已有更新版本修复该漏洞，建议受漏洞影响的用户升级组件到最新版本。参考链接：https://github.com/aio-libs/aiohttp/releases/tag/v3.9.2<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-44487</b></summary>
  Name: Apache HTTP/2 协议拒绝服务漏洞(CVE-2023-44487)<p>
  CategoryType: WEB<p>
  Level: <p>
  SubmitTime: 2023-10-09 14:15:00
  Describe: HTTP/2 网络协议是HTTP(超文本传输协议)的第二个版本，通过客户端和服务器之间的多路复用(即：同时在单个连接上发送多个HTTP请求和响应)提高数据传输的性能和效率，互联网中约 62% 的服务使用 HTTP/2 协议。HTTP/2 协议的 Rapid Reset 缺陷指攻击者可以在 HTTP/2 协议中创建新的多路复用流，然后立即发送取消流(RST_STREAM)，导致服务器不断分配资源处理流的创建和取消请求，最终资源耗尽导致拒绝服务。目前此漏洞已被在野利用，并且影响产品较多，目前 Netty、Go、Apache tomcat、grpc-go、jetty、nghttp2、Apache traffic server、Nginx、Vespa Cloud等修复该漏洞。Nginx 默认配置允许客户端最多保持1000个HTTP连接(可通过 keepalive 配置)，默认配置下不受该漏洞影响。<p>
  DefenseSolution: 一、建议受影响用户升级至以下版本:(1) Netty >= 4.1.100.Final：参考链接：https://github.com/netty/netty/releases/tag/netty-4.1.100.Final(2) Go >= 1.21.3、1.20.10：参考链接：https://github.com/golang/go/tags(3) Apache Tomcat >= 11.0.0-M12、10.1.14、9.0.81、8.5.94：参考链接：https://tomcat.apache.org/security-11.htmlFixed_in_Apache_Tomcat_11.0.0-M12参考链接：https://tomcat.apache.org/security-10.htmlFixed_in_Apache_Tomcat_10.1.14参考链接：https://tomcat.apache.org/security-9.htmlFixed_in_Apache_Tomcat_9.0.81参考链接：https://tomcat.apache.org/security-8.htmlFixed_in_Apache_Tomcat_8.5.94(4) grpc-go >= 1.58.3、1.57.1、1.56.3：参考链接：https://github.com/grpc/grpc-go/releases(5) jetty >= 12.0.2、10.0.17、11.0.17、9.4.53.v20231009：参考链接：https://github.com/eclipse/jetty.project/releases(6) nghttp2 >= v1.57.0：参考链接：https://github.com/nghttp2/nghttp2/releases(7) Apache Traffic Server >= 8.1.9、9.2.3：参考链接：https://github.com/apache/trafficserver/tags二、缓解方案(1) 启用waf或ddos防御相关安全系统（此类系统一般会有速率限制，可间接缓解该漏洞）；(2) 避免将应用完全暴露至公网；(3) 在Web服务上禁用HTTP2协议<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-12243</b></summary>
  Name: CVE-2024-12243(CVE-2024-12243)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2025-02-11 08:15:00
  Describe: A flaw was found in GnuTLS, which relies on libtasn1 for ASN.1 data processing. Due to an inefficient algorithm in libtasn1, decoding certain DER-encoded certificate data can take excessive time, leading to increased resource consumption. This flaw allows a remote attacker to send a specially crafted certificate, causing GnuTLS to become unresponsive or slow, resulting in a denial-of-service condition.<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
</details>

<details><summary><b>
  CVE-2024-12133</b></summary>
  Name: CVE-2024-12133(CVE-2024-12133)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2025-02-11 08:15:00
  Describe: A flaw in libtasn1 causes inefficient handling of specific certificate data. When processing a large number of elements in a certificate, libtasn1 takes much longer than expected, which can slow down or even crash the system. This flaw allows an attacker to send a specially crafted certificate, causing a denial of service attack.<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
</details>

<details><summary><b>
  CVE-2024-28085</b></summary>
  Name: util-linux 权限提升漏洞(CVE-2024-28085)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-03-28 11:15:00
  Describe: util-linux是由 Linux 内核组织分发的标准包，util-linux软件包包含许多工具，能够执行各种任务，如文件和磁盘管理、性能监控等。util-linux 版本2.40之前在wall命令中存在漏洞，由于在通过命令行参数处理输入时未正确过滤转义序列，如果mesg被设置为y并且wall被设置了setgid权限，则非特权用户可在其他用户终端上放置任意文本，比如在其他用户的终端上创建虚假的sudo提示符，并诱骗其输入密码，成功利用该漏洞可能导致信息泄露、帐户接管或权限提升等。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-39804</b></summary>
  Name: GNU Tar 安全漏洞(CVE-2023-39804)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-03-27 20:15:00
  Describe: GNU Tar是美国GNU社区的一套用于创建tar格式文件的工具。 GNU Tar 1.0版本至1.34版本存在安全漏洞，该漏洞源于PAX存档中的扩展属性处理不当，允许远程攻击者在目标系统上执行任意代码。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-37371</b></summary>
  Name: MIT Kerberos 安全漏洞(CVE-2024-37371)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-06-29 15:15:00
  Describe: MIT Kerberos是美国麻省理工学院（MIT）的一个用于在网络集群中进行身份验证的软件。Kerberos 同时作为一种网络认证协议，其设计目标是通过密钥系统为客户机 / 服务器应用程序提供强大的认证服务。 MIT Kerberos 5 (krb5) 1.21.3之前版本存在安全漏洞。攻击者利用该漏洞可以通过发送带有无效长度字段的消息令牌，在 GSS 消息令牌处理期间导致无效内存读取。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-9143</b></summary>
  Name: OpenSSL 缓冲区错误漏洞(CVE-2024-9143)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-10-17 09:15:00
  Describe: OpenSSL是OpenSSL团队的一个开源的能够实现安全套接层（SSLv2/v3）和安全传输层（TLSv1）协议的通用加密库。该产品支持多种加密算法，包括对称密码、哈希算法、安全散列算法等。 OpenSSL存在缓冲区错误漏洞，该漏洞源于允许越界内存写入，从而导致应用程序崩溃。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-29383</b></summary>
  Name: shadow 注入漏洞(CVE-2023-29383)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-04-15 14:15:00
  Describe: shadow是一套用于维护Debian系统的工具套件。 shadow 4.13版本存在安全漏洞。攻击者利用该漏洞导致系统拒绝服务。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-2511</b></summary>
  Name: OpenSSL 安全漏洞(CVE-2024-2511)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-04-09 06:15:00
  Describe: OpenSSL是OpenSSL团队的一个开源的能够实现安全套接层（SSLv2/v3）和安全传输层（TLSv1）协议的通用加密库。该产品支持多种加密算法，包括对称密码、哈希算法、安全散列算法等。 OpenSSL 存在安全漏洞，该漏洞源于攻击者可能会利用某些服务器配置来触发无限制的内存增长，从而导致拒绝服务。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-5535</b></summary>
  Name: OpenSSL 安全漏洞(CVE-2024-5535)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-06-28 03:15:00
  Describe: OpenSSL是OpenSSL团队的一个开源的能够实现安全套接层（SSLv2/v3）和安全传输层（TLSv1）协议的通用加密库。该产品支持多种加密算法，包括对称密码、哈希算法、安全散列算法等。 OpenSSL 3.3.2之前、3.2.3之前、3.1.7 之前、3.0.15 之前、1.1.1za之前版本存在安全漏洞，该漏洞源于使用空的支持客户端协议缓冲区调用 OpenSSL API 函数 SSL_select_next_proto 可能会导致崩溃。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-4741</b></summary>
  Name: OpenSSL 资源管理错误漏洞(CVE-2024-4741)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-11-14 03:15:00
  Describe: OpenSSL是OpenSSL团队的一个开源的能够实现安全套接层（SSLv2/v3）和安全传输层（TLSv1）协议的通用加密库。该产品支持多种加密算法，包括对称密码、哈希算法、安全散列算法等。 OpenSSL存在安全漏洞，该漏洞源于调用OpenSSL API SSL_free_buffers函数时存在释放后重用漏洞。受影响的产品和版本：OpenSSL 3.3版本，3.2版本，3.1版本，3.0版本，1.1.1版本。<p>
  DefenseSolution: 厂商已发布了漏洞修复程序，请及时关注更新：https://cert-portal.siemens.com/productcert/html/ssa-354112.html<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-50868</b></summary>
  Name: bind 安全漏洞(CVE-2023-50868)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-02-15 08:15:00
  Describe: DNS 协议（RFC 5155 中，当跳过 RFC 9276 指导时）的 "Closest Encloser Proof "方面允许远程攻击者在随机子域攻击（又称 "NSEC3 "问题）中通过 DNSSEC 响应导致拒绝服务（SHA-1 计算消耗 CPU）。RFC 5155 规范暗示，在某些情况下，算法必须对散列函数执行数千次迭代。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-37370</b></summary>
  Name: MIT Kerberos 安全漏洞(CVE-2024-37370)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-06-29 14:15:00
  Describe: MIT Kerberos是美国麻省理工学院（MIT）的一个用于在网络集群中进行身份验证的软件。Kerberos 同时作为一种网络认证协议，其设计目标是通过密钥系统为客户机 / 服务器应用程序提供强大的认证服务。 MIT Kerberos 5 1.21.3之前版本存在安全漏洞。攻击者利用该漏洞可以修改机密 GSS krb5 包装令牌的纯文本 Extra Count 字段，导致解包后的令牌在应用程序中显得被截断。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-28835</b></summary>
  Name: GnuTLS 安全漏洞(CVE-2024-28835)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-03-21 22:15:00
  Describe: GnuTLS是一款免费的用于实现SSL、TLS和DTLS协议的安全通信库。 GnuTLS 存在安全漏洞，该漏洞源于尝试使用 certtool --verify-chain命令验证特制的 pem 包时，可能会导致应用程序崩溃。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-28834</b></summary>
  Name: GnuTLS 信息泄露漏洞(CVE-2024-28834)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-03-22 06:15:00
  Describe: GnuTLS是一款免费的用于实现SSL、TLS和DTLS协议的安全通信库。 GnuTLS 存在信息泄露漏洞，该漏洞源于应用容易受 Minerva 侧通道信息泄露的影响。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-7008</b></summary>
  Name: systemd 安全漏洞(CVE-2023-7008)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-12-24 05:15:00
  Describe: systemd是德国Lennart Poettering个人开发者的一款基于Linux的系统和服务管理器。该产品兼容了SysV和LSB的启动脚本，且提供了一个用来表示系统服务间依赖关系的框架。 systemd systemd-resolved 存在安全漏洞，该漏洞源于可能允许 systemd-resolved 接受 DNSSEC 签名域的记录。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-50387</b></summary>
  Name: bind 安全漏洞(CVE-2023-50387)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-02-15 08:15:00
  Describe: DNS 协议的某些 DNSSEC 方面（在 RFC 4033、4034、4035、6840 和相关 RFC 中）允许远程攻击者通过一个或多个 DNSSEC 响应造成拒绝服务（CPU 消耗），也称为“KeyTrap”问题。问题之一是，当某个区域具有许多 DNSKEY 和 RRSIG 记录时，协议规范意味着算法必须评估 DNSKEY 和 RRSIG 记录的所有组合。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-0727</b></summary>
  Name: OpenSSL 安全漏洞(CVE-2024-0727)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-01-27 01:15:00
  Describe: OpenSSL是OpenSSL团队的一个开源的能够实现安全套接层（SSLv2/v3）和安全传输层（TLSv1）协议的通用加密库。该产品支持多种加密算法，包括对称密码、哈希算法、安全散列算法等。 OpenSSL存在安全漏洞，该漏洞源于NULL指针取消引用。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-4641</b></summary>
  Name: shadow 安全漏洞(CVE-2023-4641)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-12-28 08:15:00
  Describe: shadow是一套用于维护Debian系统的工具套件。utils是Fred Smith个人开发者的一个实用程序。 shadow-utils存在安全漏洞，该漏洞源于无法清理用于存储第一个条目的缓冲区，这可能允许具有足够访问权限的攻击者从内存中检索密码。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-5678</b></summary>
  Name: OpenSSL 代码问题漏洞(CVE-2023-5678)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-11-07 08:15:00
  Describe: OpenSSL是OpenSSL团队的一个开源的能够实现安全套接层（SSLv2/v3）和安全传输层（TLSv1）协议的通用加密库。该产品支持多种加密算法，包括对称密码、哈希算法、安全散列算法等。 OpenSSL存在安全漏洞，该漏洞源于使用函数DH_generate_key（）生成 X9.42 DH密钥时存在安全漏洞。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-0553</b></summary>
  Name: GnuTLS 敏感信息泄露漏洞(CVE-2024-0553)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-01-17 04:15:00
  Describe: 在 GnuTLS 中发现漏洞。RSA-PSK ClientKeyExchange 中对畸形密文的响应时间与带有正确 PKCS#1 v1.5 填充的密文的响应时间不同。这个问题可能允许远程攻击者在 RSA-PSK 密钥交换中执行定时侧信道攻击，从而可能导致敏感数据泄漏。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-0567</b></summary>
  Name: GnuTLS 拒绝服务漏洞(CVE-2024-0567)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-01-17 06:15:00
  Describe: 在 GnuTLS 中发现一个漏洞，在该漏洞中，驾驶舱（使用 gnuTLS）会拒绝具有分布式信任的证书链。该问题发生在使用 cockpit-certificate-ensure 验证证书链时。该漏洞允许未经验证的远程客户端或攻击者发起拒绝服务攻击。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-47038</b></summary>
  Name: Perl 安全漏洞(CVE-2023-47038)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-12-19 06:15:00
  Describe: Perl是PERL社区的一款通用、解释型、动态的跨平台编程语言。 Perl 5.30.0 到 5.38.0版本存在安全漏洞，该漏洞源于当 Perl 编译精心设计的正则表达式时，允许攻击者在堆分配的缓冲区中控制字节缓冲区溢出。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-5981</b></summary>
  Name: GnuTLS安全漏洞(CVE-2023-5981)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-11-29 04:15:00
  Describe: 发现了一种漏洞，即RSA-PSK客户端密钥交换中对于格式错误的密文的响应时间与正确的PKCS＃1 v1.5填充的密文的响应时间不同。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-36054</b></summary>
  Name: MIT Kerberos 缓冲区错误漏洞(CVE-2023-36054)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-08-08 11:15:00
  Describe: MIT Kerberos是美国麻省理工学院（MIT）的一个用于在网络集群中进行身份验证的软件。Kerberos 同时作为一种网络认证协议，其设计目标是通过密钥系统为客户机 / 服务器应用程序提供强大的认证服务。 MIT Kerberos 5 1.20.2之前版本、1.21.x版本至1.21.1之前版本存在安全漏洞，该漏洞源于lib/kadm5/kadm_rpc_xdr.c释放未初始化的指针，导致kadmind崩溃。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-29491</b></summary>
  Name: ncurses 缓冲区错误漏洞(CVE-2023-29491)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-04-14 17:15:00
  Describe: ncurses是一个字符终端处理库，它能够提供一系列函数以供用户调用并生成基于文本的用户界面。 ncurses 6.4 20230408之前版本存在安全漏洞。攻击者利用该漏洞导致内存损坏。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-3446</b></summary>
  Name: OpenSSL 安全漏洞(CVE-2023-3446)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-07-20 04:15:00
  Describe: OpenSSL是OpenSSL团队的一个开源的能够实现安全套接层（SSLv2/v3）和安全传输层（TLSv1）协议的通用加密库。该产品支持多种加密算法，包括对称密码、哈希算法、安全散列算法等。 OpenSSL存在安全漏洞，该漏洞源于检查DH密钥或参数花费过多时间，可能会导致拒绝服务。受影响的产品和版本：OpenSSL 3.1版本，3.0版本，1.1.1版本，1.0.2版本。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
</details>

<details><summary><b>
  CVE-2023-31484</b></summary>
  Name: Comprehensive Perl Archive Network 信任管理问题漏洞(CVE-2023-31484)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-04-29 16:15:00
  Describe: Comprehensive Perl Archive Network（Cpan）是一个包含超过 200,000 个 Perl 编程语言模块的存储库。 Comprehensive Perl Archive Network 2.35之前版本存在安全漏洞，该漏洞源于在通过HTTPS下载分发时不会验证TLS证书。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-3817</b></summary>
  Name: OpenSSL 安全漏洞(CVE-2023-3817)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-08-01 08:15:00
  Describe: OpenSSL是OpenSSL团队的一个开源的能够实现安全套接层（SSLv2/v3）和安全传输层（TLSv1）协议的通用加密库。该产品支持多种加密算法，包括对称密码、哈希算法、安全散列算法等。 OpenSSL存在安全漏洞，该漏洞源于使用DH_check（）等函数来检查DH参数时会花费较长时间，从而导致拒绝服务（DoS）。受影响的产品和版本：OpenSSL 3.1版本，3.0版本，1.1.1版本，1.0.2版本。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
</details>

<details><summary><b>
  CVE-2023-2650</b></summary>
  Name: OpenSSL 安全漏洞(CVE-2023-2650)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-05-31 06:15:00
  Describe: OpenSSL是OpenSSL团队的一个开源的能够实现安全套接层（SSLv2/v3）和安全传输层（TLSv1）协议的通用加密库。该产品支持多种加密算法，包括对称密码、哈希算法、安全散列算法等。 OpenSSL存在安全漏洞，该漏洞源于处理一些特制的ASN.1对象标识符可能非常慢，这可能会导致拒绝服务。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
</details>

<details><summary><b>
  CVE-2021-36087</b></summary>
  Name: SELinux 缓冲区错误漏洞(CVE-2021-36087)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2021-07-01 19:15:00
  Describe: SELinux是美国国家安全局（National Security Agency）的一种采用安全架构的Linux子系统，它能够让管理员更好地管控哪些人可以访问系统。 SELinux 3.2版本存在缓冲区错误漏洞，该漏洞源于SELinux 3.2中的CIL编译器在\"ebitmap match any\"中有一个基于堆的缓冲区溢出。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2021-36084</b></summary>
  Name: SELinux 资源管理错误漏洞(CVE-2021-36084)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2021-07-01 19:15:00
  Describe: SELinux是美国国家安全局（National Security Agency）的一种采用安全架构的Linux子系统，它能够让管理员更好地管控哪些人可以访问系统。 SELinux 存在安全漏洞，该漏洞源于SELinux 3.2 中的 CIL 编译器在 __cil_verify_classperms 中有一个 use-after-free（从 __cil_verify_classpermission 和 __cil_pre_verify_helper 调用）。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-0466</b></summary>
  Name: OpenSSL 信任管理问题漏洞(CVE-2023-0466)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-03-29 07:15:00
  Describe: OpenSSL是OpenSSL团队的一个开源的能够实现安全套接层（SSLv2/v3）和安全传输层（TLSv1）协议的通用加密库。该产品支持多种加密算法，包括对称密码、哈希算法、安全散列算法等。 OpenSSL存在信任管理问题漏洞，该漏洞源于在进行证书验证时隐式启用证书策略检查，允许策略无效或不正确的证书通过证书验证的检查。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
</details>

<details><summary><b>
  CVE-2021-36086</b></summary>
  Name: SELinux 资源管理错误漏洞(CVE-2021-36086)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2021-07-01 19:15:00
  Describe: SELinux是美国国家安全局（National Security Agency）的一种采用安全架构的Linux子系统，它能够让管理员更好地管控哪些人可以访问系统。 SELinux 3.2版本存在安全漏洞，该漏洞源于SELinux的CIL编译器在\"CIL reset classperms\"中有一个use-after-free。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2021-36085</b></summary>
  Name: SELinux 资源管理错误漏洞(CVE-2021-36085)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2021-07-01 19:15:00
  Describe: SELinux是美国国家安全局（National Security Agency）的一种采用安全架构的Linux子系统，它能够让管理员更好地管控哪些人可以访问系统。 SELinux 3.2版本存在安全漏洞，该漏洞源于SELinux的CIL编译器在\"CIL verify classperms\"中有一个after-free。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-0361</b></summary>
  Name: GNU TLS 信息泄露漏洞（CVE-2023-0361）<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-02-16 10:15:00
  Describe: 在GnuTLS中发现了处理RSA ClientKeyExchange消息的定时侧信道。这个侧通道足以在Bleichenbacher式攻击中通过网络恢复以RSA密文加密的密钥。要成功解密，攻击者需要向易受攻击的服务器发送大量特制消息。通过从ClientKeyExchange消息中恢复密钥，攻击者将能够解密通过该连接交换的应用程序数据。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
</details>

<details><summary><b>
  CVE-2022-4304</b></summary>
  Name: OpenSSL 安全漏洞（CVE-2022-4304）<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-02-09 12:15:00
  Describe: 在OpenSSL的RSA解密实现中存在一个基于时间的侧信道，它足以在Bleichenbacher式的攻击中通过网络恢复一个明文。为了实现成功的解密，攻击者必须能够发送大量的解密试验信息。该漏洞影响到所有RSA填充模式。PKCS#1 v1.5，RSA-OEAP和RSASVE。例如，在TLS连接中，RSA通常被客户端用来向服务器发送加密的预主密码。观察到客户端和服务器之间真实连接的攻击者可以利用这个缺陷向服务器发送试用信息，并记录处理这些信息的时间。在足够多的信息之后，攻击者可以恢复用于原始连接的预主密码，从而能够解密通过该连接发送的应用数据。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
</details>

<details><summary><b>
  CVE-2022-4450</b></summary>
  Name: OpenSSL拒绝服务漏洞（CVE-2022-4450）<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-02-09 12:15:00
  Describe: 函数PEM_read_bio_ex()从BIO中读取一个PEM文件，并解析和解码 "名称"（例如 "CERTIFICATE"）、任何头数据和有效载荷数据。如果该函数成功，那么 "name_out"、"header "和 "data "参数将被填充为包含相关解码数据的缓冲区指针。调用者负责释放这些缓冲区。有可能构建一个PEM文件，其结果是0字节的有效载荷数据。在这种情况下，PEM_read_bio_ex()将返回一个失败的代码，但会用一个已经被释放的缓冲区的指针来填充标题参数。如果调用者也释放了这个缓冲区，那么将发生双重释放。这很可能导致崩溃。这可能被有能力提供恶意PEM文件进行解析的攻击者所利用，从而实现拒绝服务攻击。函数PEM_read_bio()和PEM_read()是对PEM_read_bio_ex()的简单包装，因此这些函数也直接受到影响。这些函数还被其他一些OpenSSL函数间接调用，包括PEM_X509_INFO_read_bio_ex()和SSL_CTX_use_serverinfo_file()，这些函数也存在漏洞。这些函数的一些OpenSSL内部使用没有漏洞，因为如果PEM_read_bio_ex()返回失败代码，调用者不会释放头参数。这些位置包括PEM_read_bio_TYPE()函数，以及OpenSSL 3.0中引入的解码器。OpenSSL的asn1parse命令行应用程序也受到这个问题的影响。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
</details>

<details><summary><b>
  CVE-2022-1304</b></summary>
  Name: E2fsprogs 缓冲区错误漏洞(CVE-2022-1304)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2022-04-15 13:15:00
  Describe: E2fsprogs是一套用以维护ext2、ext3和ext4文件系统的工具程序集。
E2fsprogs 1.46.5 版本存在安全漏洞，该漏洞源于应用中存在越界读取写入问题。攻击者利用该漏洞可以导致分段错误，并且可以通过特制文件系统执行任意代码。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2022-42898</b></summary>
  Name: MIT Kerberos 输入验证错误漏洞(CVE-2022-42898)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2022-12-25 22:15:00
  Describe: MIT Kerberos是美国麻省理工学院（MIT）的一个用于在网络集群中进行身份验证的软件。Kerberos 同时作为一种网络认证协议，其设计目标是通过密钥系统为客户机 / 服务器应用程序提供强大的认证服务。 MIT Kerberos 存在安全漏洞。目前尚无此漏洞的相关信息，请随时关注CNNVD或厂商公告。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
</details>

<details><summary><b>
  CVE-2023-0286</b></summary>
  Name: OpenSSL拒绝服务漏洞（CVE-2023-0286）<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-02-09 12:15:00
  Describe: OpenSSL 是一个用于加密和安全通信的开源工具包。受影响版本的 OpenSSL 的 X.509 GeneralName 中存在 X.400 地址类型混淆漏洞。由于 X.400 地址被解析为 ASN1_STRING，但 GENERAL_NAME 的公开的结构体定义中错误地将 x400 Address 字段类型声明为 ASN1_TYPE，导致 OpenSSL 的 GENERAL_NAME_cmp 函数将此字段解释为 ASN1_TYPE。当 OpenSSL 启用 CRL 校验时（如应用程序设置 X509_V_FLAG_RL_CHECK 标志），攻击者向 memcmp 调用传递任意指针，进而读取内存或造成拒绝服务。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
</details>

<details><summary><b>
  CVE-2023-0464</b></summary>
  Name: OpenSSL 验证 X.509 策略约束存在拒绝服务漏洞(CVE-2023-0464)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-03-23 09:15:00
  Describe: OpenSSL 是一个开源的加密库，X.509 策略约束用于限制证书策略的使用范围，X.509 证书链是指由一个或多个数字证书构成的证书链，用于验证远程服务器或客户端的身份。
OpenSSL 受影响版本中验证包含策略约束的 X.509 证书链时存在拒绝服务漏洞，当用户通过在命令行中添加 -policy 参数或调用 X509_VERIFY_PARAM_set1_policies() 函数来启用 OpenSSL 的策略处理机制时，攻击者可通过创建恶意的 X.509 证书链利用此漏洞，该证书链会触发计算资源的指数使用并造成拒绝服务。用户可通过关闭 OpenSSL 的策略处理机制缓解此漏洞(默认关闭)。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
</details>

<details><summary><b>
  CVE-2023-0465</b></summary>
  Name: OpenSSL 信任管理问题漏洞(CVE-2023-0465)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-03-29 07:15:00
  Describe: OpenSSL是OpenSSL团队的一个开源的能够实现安全套接层（SSLv2/v3）和安全传输层（TLSv1）协议的通用加密库。该产品支持多种加密算法，包括对称密码、哈希算法、安全散列算法等。 OpenSSL存在信任管理问题漏洞，该漏洞源于在验证证书时使用非默认选项的应用程序可能容易受到恶意CA的攻击以规避某些检查，恶意CA可以使用它来故意声明无效的证书策略，以便完全规避对证书的策略检查。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
</details>

<details><summary><b>
  CVE-2023-0215</b></summary>
  Name: OpenSSL 拒绝服务漏洞（CVE-2023-0215）<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-02-09 12:15:00
  Describe: 公共API函数BIO_new_NDEF是一个辅助函数，用于通过BIO串流ASN.1数据。它主要用于OpenSSL内部，以支持SMIME、CMS和PKCS7的流媒体功能，但也可以由最终用户应用程序直接调用。该函数从调用者那里接收一个BIO，将一个新的BIO_f_asn1过滤器BIO预加到它的前面，形成一个BIO链，然后将BIO链的新头返回给调用者。在某些情况下，例如CMS接收方的公钥无效，新的过滤器BIO会被释放，函数会返回一个表示失败的NULL结果。然而，在这种情况下，BIO链没有被正确清理，调用者传递的BIO仍然保留着对先前释放的过滤器BIO的内部指针。如果调用者继续在BIO上调用BIO_pop()，那么将发生使用后释放。这很可能会导致崩溃。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
</details>

<details><summary><b>
  CVE-2022-29458</b></summary>
  Name: ncurses 缓冲区错误漏洞(CVE-2022-29458)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2022-04-19 13:15:00
  Describe: ncurses是一个字符终端处理库，它能够提供一系列函数以供用户调用并生成基于文本的用户界面。 ncurses 6.3 存在安全漏洞，该漏洞源于 在 terminfo 库的 tinfo/read_entry.c 中的 convert_strings 中存在越界读取和分段违规。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
</details>

<details><summary><b>
  CVE-2022-4415</b></summary>
  Name: systemd 信息泄露漏洞(CVE-2022-4415)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-01-12 07:15:00
  Describe: systemd是德国Lennart Poettering个人开发者的一款基于Linux的系统和服务管理器。该产品兼容了SysV和LSB的启动脚本，且提供了一个用来表示系统服务间依赖关系的框架。 systemd存在安全漏洞，该漏洞源于systemd-coredump不遵循fs.suid_dumpable内核设置导致本地信息泄露。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
</details>

<details><summary><b>
  CVE-2022-3821</b></summary>
  Name: Mapbox gl-native 拒绝服务漏洞(CVE-2022-38216)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2022-11-09 14:15:00
  Describe:  Mapbox是美国Mapbox公司的一个用于移动和 Web 应用程序的位置数据平台。  
 Mapbox gl-native 10.6.1之前版本存在安全漏洞，该漏洞源于存在整数溢出，溢出是由创建新图像时图像高度和宽度值过大引起的，并允许越界写入，可能会导致Mapbox进程崩溃。 <p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
</details>

<details><summary><b>
  CVE-2022-48303</b></summary>
  Name: GNU Tar 缓冲区错误漏洞(CVE-2022-48303)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-01-30 20:15:00
  Describe: GNU Tar是美国GNU社区的一套用于创建tar格式文件的工具。 GNU Tar 1.34及之前版本存在安全漏洞，该漏洞源于存在一个单字节越界读取，导致使用未初始化的内存进行条件跳转。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2020-16156</b></summary>
  Name: cpanminus 数据伪造问题漏洞(CVE-2020-16156)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2021-12-14 10:15:00
  Describe: cpanminus是一个脚本，用于从 CPAN 获取、解压、构建和安装模块，不执行其他任何操作。 cpanminus 2.28版本存在安全漏洞，该漏洞源于包允许绕过签名验证。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2025-43859</b></summary>
  Name: h11 环境问题漏洞(CVE-2025-43859)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2025-04-25 11:15:00
  Describe: h11是Nathaniel J. Smith个人开发者的一个用Python从头编写的小型HTTP/1.1库。 h11 0.16.0之前版本存在环境问题漏洞，该漏洞源于行终止符解析不当，可能导致请求夹带攻击。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2025-3360</b></summary>
  Name: glib 输入验证错误漏洞(CVE-2025-3360)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2025-04-08 05:15:00
  Describe: glib是GNOME项目的一个通用的、可移植的实用程序库。提供了许多有用的数据类型、宏、类型转换、字符串实用程序、文件实用程序、主循环抽象等。 glib 2.82.5之前版本存在输入验证错误漏洞，该漏洞源于解析无效ISO 8601时间戳时会出现整数溢出和缓冲区下读。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-52968</b></summary>
  Name: MariaDB 安全漏洞(CVE-2023-52968)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2025-03-09 15:15:00
  Describe: MariaDB是MariaDB基金会的一套免费开源的数据库管理系统，也是一个采用Maria存储引擎的MySQL分支版本。 MariaDB存在安全漏洞，该漏洞源于在mysql_derived_prepare中未准备derived时调用fix_fields_if_needed，导致find_field_in_table崩溃。以下版本受到影响：10.4.33之前版本、10.5.24之前版本、10.6.17之前版本、10.11.7之前的10.7至10.11版本、11.0.5之前版本和11.1.4之前版本。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2025-32415</b></summary>
  Name: libxml2 安全漏洞(CVE-2025-32415)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2025-04-18 09:15:00
  Describe: libxml2是GNOME开源的一个用来解析XML文档的函数库。它用C语言写成，并且能为多种语言所调用，例如C语言，C++，XSH。 libxml2 2.13.8之前版本和2.14.2之前版本存在安全漏洞，该漏洞源于xmlschemas.c中xmlSchemaIDCFillNodeTables存在堆缓冲区下读。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2025-1795</b></summary>
  Name: CVE-2025-1795<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2025-03-01 11:15:00
  Describe: During an address list folding when a separating comma ends up on a folded line and that line is to be unicode-encoded then the separator itself is also unicode-encoded. Expected behavior is that the separating comma remains a plan comma. This can result in the address header being misinterpreted by some mail servers.<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-6827</b></summary>
  Name: Gunicorn 环境问题漏洞(CVE-2024-6827)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2025-03-21 02:15:00
  Describe: Gunicorn是Gunicorn开源的一个 Python Web 服务器网关接口 HTTP 服务器。 Gunicorn 21.2.0版本存在环境问题漏洞，该漏洞源于Transfer-Encoding头验证不当，可能导致请求夹带攻击。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2025-32414</b></summary>
  Name: libxml2 安全漏洞(CVE-2025-32414)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2025-04-08 19:15:00
  Describe: libxml2是GNOME开源的一个用来解析XML文档的函数库。它用C语言写成，并且能为多种语言所调用，例如C语言，C++，XSH。 libxml2 2.13.8之前版本和2.14.x至2.14.2之前版本存在安全漏洞，该漏洞源于Python API返回值错误导致越界内存访问。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-53899</b></summary>
  Name: Virtualenv 操作系统命令注入漏洞(CVE-2024-53899)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-11-25 08:15:00
  Describe: Virtualenv是Python Packaging Authority开源的一款Python虚拟环境构建器。 Virtualenv 20.26.6之前版本存在操作系统命令注入漏洞，该漏洞源于Magic模板字符串未正确引用。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-29483</b></summary>
  Name: Eventlet 安全漏洞(CVE-2023-29483)(CVE-2023-29483)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-04-12 06:15:00
  Describe: Eventlet是Python的一个并发网络库。 Eventlet 0.35.2之前版本存在安全漏洞，该漏洞源于允许远程攻击者通过从预期的IP地址和源端口快速发送无效数据包来干扰DNS名称解析。<p>
  DefenseSolution: 建议受漏洞影响的用户升级组件到最新版本<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-35195</b></summary>
  Name: Requests 安全漏洞(CVE-2024-35195)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-05-21 13:15:00
  Describe: Requests是Python基金会的一个优雅而简单的HTTP库。通过请求，您可以非常轻松地发送HTTP / 1.1请求。无需将查询字符串手动添加到您的URL，也无需对POST数据进行表单编码。 Requests 2.32.0之前版本存在安全漏洞，该漏洞源于禁用证书验证后在连接的生命周期中持续存在，后续所有请求都将被忽略。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-5752</b></summary>
  Name: Pip 命令注入漏洞(CVE-2023-5752)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-10-26 10:17:00
  Describe: Pip是一套用于安装和管理Python软件包的工具。 pip v23.3之前版本存在安全漏洞，该漏洞源于存在注入任意配置选项调用。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2025-24855</b></summary>
  Name: xmlsoft libxslt代码执行漏洞(CVE-2025-24855)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2025-03-14 18:15:00
  Describe: 1.1.43 之前的 libxslt 中的 numbers.c 存在使用后无限制问题，因为在嵌套 XPath 评估中，XPath 上下文节点可以修改，但永远无法恢复。这与 xsltNumberFormatGetValue、xsltEvalXPathPredicate、xsltEvalXPathStringNs 和 xsltComputeSortResultInternal 有关。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-55549</b></summary>
  Name: xmlsoft libxslt代码执行漏洞(CVE-2024-55549)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2025-03-14 18:15:00
  Describe: 1.1.43 之前的 libxslt 中的 xsltGetInheritedNsList 存在一个与排除结果前缀有关的使用已释放问题。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-12087</b></summary>
  Name: CVE-2024-12087(CVE-2024-12087)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2025-01-15 10:15:00
  Describe: A path traversal vulnerability exists in rsync. It stems from behavior enabled by the `--inc-recursive` option, a default-enabled option for many client options and can be enabled by the server even if not explicitly enabled by the client. When using the `--inc-recursive` option, a lack of proper symlink verification coupled with deduplication checks occurring on a per-file-list basis could allow a server to write files outside of the client's intended destination directory. A malicious server could write malicious files to arbitrary locations named after valid directories/paths on the client.<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-21012</b></summary>
  Name: Oracle Java SE 和Oracle GraalVM 安全漏洞(CVE-2024-21012)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-04-17 14:15:00
  Describe: Oracle Java SE和Oracle GraalVM都是美国甲骨文（Oracle）公司的产品。Oracle Java SE是一款用于开发和部署桌面、服务器以及嵌入设备和实时环境中的Java应用程序。Oracle GraalVM是一套使用Java语言编写的即时编译器。该产品支持多种编程语言和执行模式。 Oracle Java SE 的 Oracle Java SE、Oracle GraalVM for JDK 和 Oracle GraalVM Enterprise Edition存在安全漏洞。攻击者利用该漏洞可以获得对数据的更新、插入或删除权限。<p>
  DefenseSolution: 厂商已发布了漏洞修复程序，请及时关注更新：https://www.oracle.com/security-alerts/cpuapr2024.html<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-21144</b></summary>
  Name: Oracle Java SE 安全漏洞(CVE-2024-21144)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-07-17 15:15:00
  Describe: Oracle Java SE是美国甲骨文（Oracle）公司的一款用于开发和部署桌面、服务器以及嵌入设备和实时环境中的Java应用程序。 Oracle Java SE 的 Oracle GraalVM Enterprise Edition存在安全漏洞。攻击者利用该漏洞导致系统拒绝服务。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-21210</b></summary>
  Name: Oracle Java SE 安全漏洞(CVE-2024-21210)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-10-16 12:15:00
  Describe: Oracle Java SE是美国甲骨文（Oracle）公司的一款用于开发和部署桌面、服务器以及嵌入设备和实时环境中的Java应用程序。 Oracle Java SE存在安全漏洞。攻击者利用该漏洞可以更新、插入或删除可访问的数据。<p>
  DefenseSolution: 厂商已发布了漏洞修复程序，请及时关注更新：https://www.oracle.com/security-alerts/cpuoct2024.html<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-6609</b></summary>
  Name: Mozilla Firefox 安全漏洞(CVE-2024-6609)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-07-10 07:15:00
  Describe: Mozilla Firefox是美国Mozilla基金会的一款开源Web浏览器。 Mozilla Firefox 127 版本存在安全漏洞，该漏洞源于当内存几乎耗尽时，从未分配的椭圆曲线密钥可能会被再次释放。<p>
  DefenseSolution: 厂商已发布了漏洞修复程序，请及时关注更新：https://www.mozilla.org/security/advisories/mfsa2024-29/ 	https://www.mozilla.org/security/advisories/mfsa2024-32/<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-21208</b></summary>
  Name: Oracle Java SE 安全漏洞(CVE-2024-21208)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-10-16 12:15:00
  Describe: Oracle Java SE和Oracle GraalVM都是美国甲骨文（Oracle）公司的产品。Oracle GraalVM是一套使用Java语言编写的即时编译器。该产品支持多种编程语言和执行模式。GraalVM Enterprise Edition是GraalVM的企业版。Oracle GraalVM是一套使用Java语言编写的即时编译器。该产品支持多种编程语言和执行模式。Oracle Java SE是一款用于开发和部署桌面、服务器以及嵌入设备和实时环境中的Java应用程序。 Oracle Java SE 的 Oracle Java SE、Oracle GraalVM for JDK和Oracle GraalVM Enterprise Edition存在安全漏洞。攻击者利用该漏洞导致系统拒绝服务。<p>
  DefenseSolution: 厂商已发布了漏洞修复程序，请及时关注更新：https://www.oracle.com/security-alerts/cpuoct2024.html<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-4076</b></summary>
  Name: ISC BIND 安全漏洞(CVE-2024-4076)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-07-24 07:15:00
  Describe: ISC BIND是ISC开源的一套实现了DNS协议的开源软件。 ISC BIND 9存在安全漏洞，该漏洞源于同时提供陈旧缓存数据和权威区域内容时会导致断言失败。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-12088</b></summary>
  Name: CVE-2024-12088(CVE-2024-12088)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2025-01-15 10:15:00
  Describe: A flaw was found in rsync. When using the `--safe-links` option, rsync fails to properly verify if a symbolic link destination contains another symbolic link within it. This results in a path traversal vulnerability, which may lead to arbitrary file write outside the desired directory.<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-12086</b></summary>
  Name: CVE-2024-12086(CVE-2024-12086)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2025-01-15 10:15:00
  Describe: A flaw was found in rsync. It could allow a server to enumerate the contents of an arbitrary file from the client's machine. This issue occurs when files are being copied from a client to a server. During this process, the rsync server will send checksums of local data to the client to compare with in order to determine what data needs to be sent to the server. By sending specially constructed checksum values for arbitrary files, an attacker may be able to reconstruct the data of those files byte-by-byte based on the responses from the client.<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-12747</b></summary>
  Name: CVE-2024-12747(CVE-2024-12747)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2025-01-15 10:15:00
  Describe: A flaw was found in rsync. This vulnerability arises from a race condition during rsync's handling of symbolic links. Rsync's default behavior when encountering symbolic links is to skip them. If an attacker replaced a regular file with a symbolic link at the right time, it was possible to bypass the default behavior and traverse symbolic links. Depending on the privileges of the rsync process, an attacker could leak sensitive information, potentially leading to privilege escalation.<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-26130</b></summary>
  Name: python-cryptography 安全漏洞(CVE-2024-26130)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-02-22 09:15:00
  Describe: python-cryptography是Cryptographic团队的一个应用于加密的 Python 代码库。 python-cryptography 38.0.0版本至42.0.4之前版本存在安全漏洞，该漏洞源于NULL指针取消引用，从而导致Python进程崩溃。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-21068</b></summary>
  Name: Oracle Java SE 安全漏洞(CVE-2024-21068)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-04-17 14:15:00
  Describe: Oracle Java SE和Oracle GraalVM都是美国甲骨文（Oracle）公司的产品。Oracle Java SE是一款用于开发和部署桌面、服务器以及嵌入设备和实时环境中的Java应用程序。Oracle GraalVM是一套使用Java语言编写的即时编译器。该产品支持多种编程语言和执行模式。 Oracle Java SE 的 Oracle Java SE、Oracle GraalVM for JDK 和 Oracle GraalVM Enterprise Edition存在安全漏洞。攻击者利用该漏洞可以获得对数据的更新、插入或删除权限。<p>
  DefenseSolution: 厂商已发布了漏洞修复程序，请及时关注更新：https://www.oracle.com/security-alerts/cpuapr2024.html<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-12085</b></summary>
  Name: CVE-2024-12085(CVE-2024-12085)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2025-01-15 10:15:00
  Describe: A flaw was found in the rsync daemon which could be triggered when rsync compares file checksums. This flaw allows an attacker to manipulate the checksum length (s2length) to cause a comparison between a checksum and uninitialized memory and leak one byte of uninitialized stack data at a time.<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-52804</b></summary>
  Name: Tornado 安全漏洞(CVE-2024-52804)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-11-23 08:15:00
  Describe: Tornado是中国龙卷风科技（Tornado）社区的一个Python Web框架和异步网络库。该库通过使用非阻塞网络I / O，可以扩展到成千上万的开放连接，使其非常适合 长时间轮询， WebSocket和其他需要与每个用户建立长期连接的应用程序。 Tornado 6.4.2之前版本存在安全漏洞，该漏洞源于用于解析 HTTP Cookie 的算法有时具有二次复杂度，导致在解析恶意制作的 Cookie 标头时 CPU 消耗过多。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-34069</b></summary>
  Name: Pallets Werkzeug 安全漏洞(CVE-2024-34069)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-05-07 07:15:00
  Describe: Pallets Werkzeug是一款WSGI Web应用程序库。 Pallets Werkzeug 3.0.3之前版本存在安全漏洞，该漏洞源于Werkzeug 调试器在与攻击者控制的域交互时容易受到远程执行的影响。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-34397</b></summary>
  Name: GNOME GLib 安全漏洞(CVE-2024-34397)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-05-08 10:15:00
  Describe: GNOME GLib是一套用于创建图形用户界面的多平台工具包，是GTK+和GNOME工程的基础底层核心程序库。 GNOME GLib 2.78.5 之前、2.80.1 之前版本存在安全漏洞，该漏洞源于GDBus 信号订阅容易受到单播欺骗。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-35235</b></summary>
  Name: OpenPrinting CUPS 安全漏洞(CVE-2024-35235)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-06-12 07:16:00
  Describe: OpenPrinting CUPS是OpenPrinting公司的一个适用于 Linux® 和其他类 Unix® 操作系统的基于标准的开源打印系统。 OpenPrinting CUPS 2.4.8 及之前版本存在安全漏洞，该漏洞源于当使用指向符号链接的 Listen 配置项启动 cupsd 服务器时，会导致 cupsd 进程对所提供参数执行任意 chmod，从而为目标提供可全局写入的访问权限。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-6602</b></summary>
  Name: Mozilla Firefox 安全漏洞(CVE-2024-6602)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-07-10 07:15:00
  Describe: Mozilla Firefox是美国Mozilla基金会的一款开源Web浏览器。 Mozilla Firefox 127 版本存在安全漏洞，该漏洞源于分配器和释放器之间的不匹配可能会导致内存损坏。<p>
  DefenseSolution: 厂商已发布了漏洞修复程序，请及时关注更新：https://www.mozilla.org/security/advisories/mfsa2024-29/ 	https://www.mozilla.org/security/advisories/mfsa2024-30/ 	https://www.mozilla.org/security/advisories/mfsa2024-31/ 	https://www.mozilla.org/security/advisories/mfsa2024-32/<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-3651</b></summary>
  Name: Idna 资源耗尽漏洞(CVE-2024-3651)(CVE-2024-3651)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-04-23 00:47:34
  Describe: IDNA此软件包的受影响版本很容易通过IDNA函数来耗尽资源耗尽。攻击者可以通过为此功能提供专门精心制作的论点来消耗大量资源，并有可能导致拒绝服务<p>
  DefenseSolution: 建议受漏洞影响的用户升级组件到最新版本<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-21096</b></summary>
  Name: Oracle MySQL 安全漏洞(CVE-2024-21096)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-04-17 14:15:00
  Describe: Oracle MySQL和Oracle MySQL Server都是美国甲骨文（Oracle）公司的产品。Oracle MySQL是一套开源的关系数据库管理系统。Oracle MySQL Server是一款关系型数据库。 Oracle MySQL 的 MySQL Server存在安全漏洞。攻击者利用该漏洞可以获得对数据的更新、插入或删除权限。<p>
  DefenseSolution: 用户可参考如下供应商提供的安全公告获得补丁信息：https://www.oracle.com/security-alerts/cpuapr2024.html<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-4032</b></summary>
  Name: cpython 安全漏洞(CVE-2024-4032)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-06-18 07:15:00
  Describe: cpython是Python基金会的用C语言实现的Python解释器。 CPython存在安全漏洞，该漏洞源于不会根据IANA Special-Purpose Address Registries的最新信息返回值。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-8088</b></summary>
  Name: Python 安全漏洞(CVE-2024-8088)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-08-23 11:15:00
  Describe: Python是Python基金会的一套开源的、面向对象的程序设计语言。该语言具有可扩展、支持模块和包、支持多种平台等特点。 Python存在安全漏洞，该漏洞源于在使用 zipfile 模块迭代 zip 存档中的条目名称时可能会因恶意制作的 zip 存档而陷入无限循环。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-21011</b></summary>
  Name: Oracle Java SE 安全漏洞(CVE-2024-21011)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-04-17 14:15:00
  Describe: Oracle Java SE和Oracle GraalVM都是美国甲骨文（Oracle）公司的产品。Oracle Java SE是一款用于开发和部署桌面、服务器以及嵌入设备和实时环境中的Java应用程序。Oracle GraalVM是一套使用Java语言编写的即时编译器。该产品支持多种编程语言和执行模式。 Oracle Java SE 的 Oracle Java SE、Oracle GraalVM for JDK 和 Oracle GraalVM Enterprise Edition存在安全漏洞。攻击者利用该漏洞导致系统拒绝服务。<p>
  DefenseSolution: 厂商已发布了漏洞修复程序，请及时关注更新：https://www.oracle.com/security-alerts/cpuapr2024.html<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-21094</b></summary>
  Name: Oracle Java SE 安全漏洞(CVE-2024-21094)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-04-17 14:15:00
  Describe: Oracle Java SE和Oracle GraalVM都是美国甲骨文（Oracle）公司的产品。Oracle Java SE是一款用于开发和部署桌面、服务器以及嵌入设备和实时环境中的Java应用程序。Oracle GraalVM是一套使用Java语言编写的即时编译器。该产品支持多种编程语言和执行模式。 Oracle Java SE 的 Oracle Java SE、Oracle GraalVM for JDK 和 Oracle GraalVM Enterprise Edition存在安全漏洞。攻击者利用该漏洞可以获得对数据的更新、插入或删除权限。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-21085</b></summary>
  Name: Oracle Java SE 安全漏洞(CVE-2024-21085)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-04-17 14:15:00
  Describe: Oracle Java SE和Oracle GraalVM都是美国甲骨文（Oracle）公司的产品。Oracle Java SE是一款用于开发和部署桌面、服务器以及嵌入设备和实时环境中的Java应用程序。Oracle GraalVM是一套使用Java语言编写的即时编译器。该产品支持多种编程语言和执行模式。 Oracle Java SE 的 Oracle Java SE 和 Oracle GraalVM Enterprise Edition存在安全漏洞。攻击者利用该漏洞导致系统拒绝服务。<p>
  DefenseSolution: 厂商已发布了漏洞修复程序，请及时关注更新：https://www.oracle.com/security-alerts/cpuapr2024.html<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-0397</b></summary>
  Name: cpython 安全漏洞(CVE-2024-0397)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-06-18 08:15:00
  Describe: cpython是Python基金会的用C语言实现的Python解释器。 cpython存在安全漏洞，该漏洞源于cert_store_stats函数和get_ca_certs函数之间存在竞争条件。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-37891</b></summary>
  Name: urllib3 安全漏洞(CVE-2024-37891)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-06-18 12:15:00
  Describe: urllib3是一款Python HTTP库。该产品具有线程安全连接池、文件发布支持等。 urllib3存在安全漏洞，该漏洞源于跨域重定向期间不会剥离代理授权请求标头。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-5569</b></summary>
  Name: zipp 资源管理错误漏洞(CVE-2024-5569)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-07-09 16:15:00
  Describe: zipp是Jason R. Coombs个人开发者的一个与 pathlib 兼容的 Zipfile 对象包装器。 zipp 3.19.1之前版本存在资源管理错误漏洞，该漏洞源于特制zip文件会导致无限循环，进而导致拒绝服务(DoS)。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-6345</b></summary>
  Name: pypa setuptools代码执行漏洞(CVE-2024-6345)(CVE-2024-6345)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-07-15 17:15:00
  Describe: setuptools 是一个便于打包、分发和安装 Python 项目的库。在pypa/setuptools的package_index模块中，存在一个安全漏洞，允许攻击者通过构造恶意的软件包URL来执行远程代码。如果这些下载功能被暴露给不受信任的输入，攻击者可能在目标系统上执行任意命令。<p>
  DefenseSolution: 建议受漏洞影响的用户升级组件setuptools至最新版本。参考链接：https://github.com/pypa/setuptools/releases<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-6923</b></summary>
  Name: Python 安全漏洞(CVE-2024-6923)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-08-02 06:15:00
  Describe: Python是Python基金会的一套开源的、面向对象的程序设计语言。该语言具有可扩展、支持模块和包、支持多种平台等特点。 Python存在安全漏洞，该漏洞源于序列化电子邮件消息时，电子邮件模块未正确引用电子邮件标头的换行符，从而允许在序列化电子邮件时进行标头注入。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-9287</b></summary>
  Name: Python 代码问题漏洞(CVE-2024-9287)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-10-23 09:15:00
  Describe: Python是Python基金会的一套开源的、面向对象的程序设计语言。该语言具有可扩展、支持模块和包、支持多种平台等特点。 Python存在安全漏洞，该漏洞源于venv模块和CLI中发现一个漏洞，其中创建虚拟环境时提供的路径名未正确引用，允许创建者将命令注入虚拟环境激活脚本。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-7592</b></summary>
  Name: Python 安全漏洞(CVE-2024-7592)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-08-20 11:15:00
  Describe: Python是Python基金会的一套开源的、面向对象的程序设计语言。该语言具有可扩展、支持模块和包、支持多种平台等特点。 Python存在安全漏洞，该漏洞源于解析器使用具有二次复杂度的算法，导致在解析该值时消耗过多的CPU资源。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-50602</b></summary>
  Name: libexpat 安全漏洞(CVE-2024-50602)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-10-27 21:15:00
  Describe: libexpat是libexpat团队的一款使用C语言编写的流式XML解析器。 libexpat 2.6.4之前版本存在安全漏洞，该漏洞源于XML_StopParser 可以停止或暂停未启动的解析器，因此XML_ResumeParser函数中存在崩溃。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-45492</b></summary>
  Name: libexpat 输入验证错误漏洞(CVE-2024-45492)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-08-30 19:15:00
  Describe: libexpat是libexpat团队的一款使用C语言编写的流式XML解析器。 libexpat 2.6.3之前版本存在输入验证错误漏洞，该漏洞源于xmlparse.c中的nextScaffoldPart在32位平台上可能导致m_groupSize整数溢出。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-6232</b></summary>
  Name: CPython 安全漏洞(CVE-2024-6232)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-09-04 05:15:00
  Describe: CPython是Python基金会的一个用C语言实现的Python解释器。 CPython存在安全漏洞，该漏洞源于容易受到正则表达式拒绝攻击。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-52533</b></summary>
  Name: GNOME GLib 安全漏洞(CVE-2024-52533)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-11-12 15:15:00
  Describe: GNOME GLib是一套用于创建图形用户界面的多平台工具包，是GTK+和GNOME工程的基础底层核心程序库。 GNOME GLib 2.82.1之前版本存在安全漏洞，该漏洞源于gio/gsocks4aproxy.c存在错误，导致缓冲区溢出。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-11168</b></summary>
  Name: Python 代码问题漏洞(CVE-2024-11168)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-11-13 14:15:00
  Describe: Python是Python基金会的一套开源的、面向对象的程序设计语言。该语言具有可扩展、支持模块和包、支持多种平台等特点。 Python存在代码问题漏洞，该漏洞源于urllib.parse.urlsplit函数和urlparse函数未正确验证括号内的主机。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-49767</b></summary>
  Name: Werkzeug 安全漏洞(CVE-2024-49767)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-10-26 12:15:00
  Describe: Werkzeug是Pallets开源的一个全面的 WSGI web 应用程序库。 Werkzeug 3.0.6之前版本存在安全漏洞，该漏洞源于解析multipart/form-data请求时，容易受到拒绝服务攻击。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-0450</b></summary>
  Name: Python 安全漏洞(CVE-2024-0450)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-03-20 08:15:00
  Describe: Python是Python基金会的一套开源的、面向对象的程序设计语言。该语言具有可扩展、支持模块和包、支持多种平台等特点。 Python 3.12.2、3.11.8、3.10.13、3.9.18 和 3.8.18 及之前版本存在安全漏洞，该漏洞源于zipfile 模块容易受到 zip炸弹攻击。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-6597</b></summary>
  Name: Python 安全漏洞(CVE-2023-6597)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-03-20 08:15:00
  Describe: Python是Python基金会的一套开源的、面向对象的程序设计语言。该语言具有可扩展、支持模块和包、支持多种平台等特点。 Python 3.12.2、3.11.8、3.10.13、3.9.18 和 3.8.18 及之前版本存在安全漏洞，该漏洞源于tempfile.TemporaryDirectory 在清理期间取消引用符号链接，攻击者利用该漏洞可以修改文件权限。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-28182</b></summary>
  Name: Nghttp2 安全漏洞(CVE-2024-28182)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-04-05 07:15:00
  Describe: Nghttp2是Nghttp2社区的一个用于实现HTTP/2的C库。 Nghttp2 1.61.0 之前版本存在安全漏洞，该漏洞源于读取无限数量的 HTTP/2 CONTINUATION 帧可能导致 CPU 使用率过高。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-2961</b></summary>
  Name: Glibc 缓冲区溢出漏洞(CVE-2024-2961)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-04-18 10:15:00
  Describe: Glibc 被披露其存在缓冲区溢出漏洞，漏洞编号CVE-2024-2961。可导致应用程序崩溃或覆盖相邻变量及攻击 PHP 引擎等危害。Glibc 是 GNU 发布的 libc 库，即 c 运行库。Glibc 是 linux 系统中最底层的 api，几乎其它任何运行库都会依赖于 Glibc。Glibc 除了封装 Linux 操作系统所提供的系统服务外，它本身也提供了许多其它一些必要功能服务的实现。

据官方描述，在 Glibc 2.39 及之前的版本中，在将字符串转换为 ISO-2022-CN-ＥXT 字符集时，Glibc 库中的 iconv() 函数可能会导致输出缓冲区溢出，并且最多溢出 4 个字节，从而导致应用程序的崩溃或相邻变量的覆盖。

目前该漏洞已被用作 PHP 引擎的攻击，是一种新的漏洞利用媒介，对 PHP 生态系统具有严重影响，在部分场景下可通过利用该漏洞将低风险漏洞（例如：任意文件读取漏洞）升级为远程代码执行漏洞，并且相关漏洞细节和 POC 均已公开。<p>
  DefenseSolution: 官方已发布漏洞补丁及修复版本，Ubuntu、Redhat 用户可参考以下链接进行升级：https://ubuntu.com/security/notices/USN-6737-1https://access.redhat.com/security/cve/cve-2024-2961临时缓解措施：1. 从 glibc- gconvo -extra 的模块配置中禁用 ISO-2022-CN-EXT 进行缓解，具体操作如下：(1) 编辑位于 /usr/lib64/gconv/gconv-modules.d/gconv-modules-extra.conf 上的文件来禁用模块以下行： from   to   module   costalias   ISO2022CNEXT//          ISO-2022-CN-EXT//module  ISO-2022-CN-EXT//       INTERNAL                ISO-2022-CN-EXT 1module  INTERNAL                ISO-2022-CN-EXT//       ISO-2022-CN-EXT 1(2) 对于 RHEL 6/7/8 以及 CentOS 6/7/8，需要编辑的文件为 /usr/lib64/gconv/gconv-modules，找到上述对应的行后，添加  进行注释禁用： from   to   module   costalias  ISO2022CNEXT//          ISO-2022-CN-EXT//module ISO-2022-CN-EXT//       INTERNAL                ISO-2022-CN-EXT 1module INTERNAL                ISO-2022-CN-EXT//       ISO-2022-CN-EXT 1(3) 不同操作系统，文件位置可能会有一些差别，可以通过 find / -name gconv-modules 命令找到对应的文件位置。2. 运行以下命令更新 iconv 缓存：sudo iconvconfig3.  通过 iconv -l | grep -E 'CN-?EXT' 命令检查是否启用了易受攻击的编码，如果已修复，则不会显示以下内容：ISO-2022-CN-EXT//ISO2022CNEXT//风险提示：禁用上述 gconv 模块可能会导致依赖于受影响模块的应用程序在转换字符时失败，在能够完全更新受影响的包之前，应将其用作临时缓解措施。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-38428</b></summary>
  Name: GNU Wget 安全漏洞(CVE-2024-38428)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-06-16 19:15:00
  Describe: GNU Wget是美国GNU社区的一套用于在网络上进行下载的自由软件，它支持通过HTTP、HTTPS以及FTP这三个最常见的TCP/IP协议下载。 GNU Wget 1.24.5 版本存在安全漏洞，该漏洞源于url.c 错误处理了 URI 的用户信息子组件中的分号，因此可能导致不安全的行为。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-45491</b></summary>
  Name: libexpat 输入验证错误漏洞(CVE-2024-45491)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-08-30 19:15:00
  Describe: libexpat是libexpat团队的一款使用C语言编写的流式XML解析器。 libexpat 2.6.3之前版本存在输入验证错误漏洞，该漏洞源于xmlparse.c中的dtdCopy在32位平台上可能导致nDefaultAtts整数溢出。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-45490</b></summary>
  Name: libexpat 安全漏洞(CVE-2024-45490)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-08-30 19:15:00
  Describe: libexpat是libexpat团队的一款使用C语言编写的流式XML解析器。 libexpat 2.6.3之前版本存在安全漏洞，该漏洞源于xmlparse.c 不会拒绝XML_ParseBuffer的负长度。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-37568</b></summary>
  Name: Authlib 安全漏洞(CVE-2024-37568)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-06-10 11:15:00
  Describe: Authlib是Authlib开源的一个构建 OAuth 和 OpenID Connect 服务器的终极 Python 库。 Authlib 1.3.1之前版本存在安全漏洞，该漏洞源于允许使用任何非对称公钥进行 HMAC 验证。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-3772</b></summary>
  Name: Pydantic 安全漏洞(CVE-2024-3772)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-04-15 19:16:00
  Describe: Pydantic是Pydantic开源的一个库。可以使用 Python 类型提示进行数据验证。 Pydantic 2.4.0之前、1.10.13之前版本存在安全漏洞，该漏洞源于允许远程攻击者通过精心设计的电子邮件字符串造成拒绝服务。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-47874</b></summary>
  Name: Starlette 安全漏洞(CVE-2024-47874)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-10-16 08:15:00
  Describe: Starlette是Encode开源的一个轻量级的 ASGI 框架/工具包。非常适合用 Python 构建异步 web 服务。 Starlette 0.40.0版本之前存在安全漏洞，该漏洞源于没有针对用户。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-1737</b></summary>
  Name: ISC BIND 安全漏洞(CVE-2024-1737)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-07-24 07:15:00
  Describe: ISC BIND是ISC开源的一套实现了DNS协议的开源软件。 ISC BIND 9存在安全漏洞，该漏洞源于如果存在大量同名的RR，数据库将会很慢。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-1975</b></summary>
  Name: ISC BIND 安全漏洞(CVE-2024-1975)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-07-24 07:15:00
  Describe: ISC BIND是ISC开源的一套实现了DNS协议的开源软件。 ISC BIND 9存在安全漏洞，该漏洞源于SIG(0)可用于耗尽CPU资源。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-4340</b></summary>
  Name: sqlparse 安全漏洞(CVE-2024-4340)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-05-01 07:15:00
  Describe: sqlparse是 Python 的非验证 SQL 解析器。它提供对 SQL 语句的解析、拆分和格式化的支持。 sqlparse 存在安全漏洞，该漏洞源于应用将嵌套的列表传递给 sqlparse.parse()，导致拒绝服务。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-27306</b></summary>
  Name: aiohttp 跨站脚本漏洞(CVE-2024-27306)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-04-19 07:15:00
  Describe: aiohttp是一个开源的用于 asyncio 和 Python 的异步 HTTP 客户端/服务器框架。 aiohttp 3.9.4之前版本存在跨站脚本漏洞，该漏洞源于使用web.static(..., show_index=True)时，生成的索引页不会转义文件名，导致服务器容易受到跨站脚本攻击。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-34062</b></summary>
  Name: tqdm 安全漏洞(CVE-2024-34062)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-05-04 02:15:00
  Describe: tqdm是tqdm开源的一个用于 Python 和 CLI 的快速、可扩展的进度条。 tqdm 4.66.3之前版本存在安全漏洞，该漏洞源于任何可选的非布尔 CLI 参数都可以通过 python 的 eval传递，允许任意代码执行。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-42367</b></summary>
  Name: aiohttp 安全漏洞(CVE-2024-42367)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-08-13 05:38:00
  Describe: aiohttp是aio-libs开源的一个开源的用于 asyncio 和 Python 的异步 HTTP 客户端/服务器框架。 aiohttp 3.10.2之前版本存在安全漏洞，该漏洞源于FileResponse类在查找压缩文件变体时没有执行与根目录相对的路径检查，并且符号链接在执行Path.stat和Path.open发送文件时会自动跟随，导致容易受到路径遍历攻击。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-52304</b></summary>
  Name: aiohttp 安全漏洞(CVE-2024-52304)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-11-19 13:15:00
  Describe: aiohttp是aio-libs开源的一个开源的用于 asyncio 和 Python 的异步 HTTP 客户端/服务器框架。 aiohttp 3.10.11及之前版本存在安全漏洞，该漏洞源于Python解析器错误地解析了块扩展中的换行符，可能导致请求走私漏洞。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-30251</b></summary>
  Name: aiohttp 安全漏洞(CVE-2024-30251)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-05-03 06:15:00
  Describe: aiohttp是一个开源的用于 asyncio 和 Python 的异步 HTTP 客户端/服务器框架。 aiohttp 3.9.4之前版本存在安全漏洞，该漏洞源于尝试解析格式错误的POST请求时会导致决绝服务。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-39689</b></summary>
  Name: Certifi 安全漏洞(CVE-2024-39689)(CVE-2024-39689)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-07-06 11:15:00
  Describe: Certifi是Certifi开源的一个 Python SSL 证书。 Certifi 2024.07.04之前版本存在安全漏洞，该漏洞源于存在合规性问题，认可来自GLOBALTRUST的根证书。<p>
  DefenseSolution: 建议受漏洞影响的用户升级组件Certifi至2024.7.4及以上最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-1135</b></summary>
  Name: Gunicorn 环境问题漏洞(CVE-2024-1135)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-04-16 16:15:00
  Describe: Gunicorn是Gunicorn开源的一个 Python Web 服务器网关接口 HTTP 服务器。 Gunicorn存在环境问题漏洞，该漏洞源于无法正确验证 Transfer-Encoding标头，造成HTTP请求走私（HRS）攻击。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-5629</b></summary>
  Name: PyMongo 安全漏洞(CVE-2024-5629)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-06-06 07:15:00
  Describe: PyMongo是MongoDB开源的一个官方 MongoDB Python 驱动程序。 PyMongo 4.6.2 版本及之前版本存在安全漏洞，该漏洞源于 bson 模块存在越界读取问题。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2025-27516</b></summary>
  Name: Jinja 安全漏洞(CVE-2025-27516)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2025-03-06 13:15:00
  Describe: Jinja是Pallets开源的一个快速、富有表现力且可扩展的模板引擎。 Jinja 3.1.6之前版本存在安全漏洞，该漏洞源于属性过滤器绕过沙箱，导致执行任意代码。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2025-27363</b></summary>
  Name: FreeType 缓冲区错误漏洞(CVE-2025-27363)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2025-03-12 06:15:00
  Describe: FreeType是FreeType开源的一款开源字体渲染库。 FreeType 2.13.0版本及之前版本存在缓冲区错误漏洞，该漏洞源于解析TrueType GX和可变字体文件时存在越界写入，可能导致执行任意代码。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-56201</b></summary>
  Name: Jinja 安全漏洞(CVE-2024-56201)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-12-24 08:15:00
  Describe: Jinja是Pallets开源的一个快速、富有表现力且可扩展的模板引擎。 Jinja 3.1.5之前版本存在安全漏洞，该漏洞源于编译器的一个错误，允许同时控制模板内容和文件名的攻击者执行任意Python代码。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-34064</b></summary>
  Name: Pallets Jinja 安全漏洞(CVE-2024-34064)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-05-07 07:15:00
  Describe: Pallets Jinja是一款使用Python语言编写的模板引擎。 Pallets Jinja 3.1.4之前版本存在安全漏洞，该漏洞源于将用户输入作为键传递给 xmlattr 过滤器时，Jinja 容易受到 HTML 属性注入。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-21147</b></summary>
  Name: Oracle Java SE 安全漏洞(CVE-2024-21147)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-07-17 15:15:00
  Describe: Oracle Java SE是美国甲骨文（Oracle）公司的一款用于开发和部署桌面、服务器以及嵌入设备和实时环境中的Java应用程序。 Oracle Java SE 的 Oracle GraalVM for JDK 和 Oracle GraalVM Enterprise Edition存在安全漏洞。攻击者利用该漏洞可以创建、删除或修改关键数据。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-56326</b></summary>
  Name: Jinja 安全漏洞(CVE-2024-56326)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-12-24 08:15:00
  Describe: Jinja是Pallets开源的一个快速、富有表现力且可扩展的模板引擎。 Jinja 3.1.5之前版本存在安全漏洞，该漏洞源于沙箱环境检测str.format调用方式不当，允许控制模板内容的攻击者执行任意Python代码。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-21131</b></summary>
  Name: Oracle Java SE 安全漏洞(CVE-2024-21131)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-07-17 15:15:00
  Describe: Oracle Java SE是美国甲骨文（Oracle）公司的一款用于开发和部署桌面、服务器以及嵌入设备和实时环境中的Java应用程序。 Oracle Java SE 的 Oracle GraalVM for JDK 和 Oracle GraalVM Enterprise Edition存在安全漏洞。攻击者利用该漏洞可以更新、插入或删除可访问的数据。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-21217</b></summary>
  Name: Oracle Java SE 安全漏洞(CVE-2024-21217)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-10-16 12:15:00
  Describe: Oracle Java SE是美国甲骨文（Oracle）公司的一款用于开发和部署桌面、服务器以及嵌入设备和实时环境中的Java应用程序。 Oracle Java SE 的 Oracle Java SE、Oracle GraalVM for JDK和Oracle GraalVM Enterprise Edition存在安全漏洞。攻击者利用该漏洞导致系统拒绝服务。<p>
  DefenseSolution: 厂商已发布了漏洞修复程序，请及时关注更新：https://www.oracle.com/security-alerts/cpuoct2024.html<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-21235</b></summary>
  Name: Oracle Java SE 安全漏洞(CVE-2024-21235)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-10-16 12:15:00
  Describe: Oracle Java SE是美国甲骨文（Oracle）公司的一款用于开发和部署桌面、服务器以及嵌入设备和实时环境中的Java应用程序。 Oracle Java SE 的 Oracle Java SE、Oracle GraalVM for JDK和Oracle GraalVM Enterprise Edition存在安全漏洞。攻击者利用该漏洞可以更新、插入或删除部分可访问数据。<p>
  DefenseSolution: 厂商已发布了漏洞修复程序，请及时关注更新：https://www.oracle.com/security-alerts/cpuoct2024.html<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-21138</b></summary>
  Name: Oracle Java SE 安全漏洞(CVE-2024-21138)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-07-17 15:15:00
  Describe: Oracle Java SE是美国甲骨文（Oracle）公司的一款用于开发和部署桌面、服务器以及嵌入设备和实时环境中的Java应用程序。 Oracle Java SE 的 Oracle GraalVM for JDK 和 Oracle GraalVM Enterprise Edition存在安全漏洞。攻击者利用该漏洞导致系统拒绝服务。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-21140</b></summary>
  Name: Oracle Java SE 安全漏洞(CVE-2024-21140)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-07-17 15:15:00
  Describe: Oracle Java SE是美国甲骨文（Oracle）公司的一款用于开发和部署桌面、服务器以及嵌入设备和实时环境中的Java应用程序。 Oracle Java SE 的 Oracle GraalVM for JDK 和 Oracle GraalVM Enterprise Edition存在安全漏洞。攻击者利用该漏洞可以更新、插入或删除可访问的数据。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-20696</b></summary>
  Name: Microsoft Windows Libarchive 安全漏洞(CVE-2024-20696)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-01-10 10:15:00
  Describe: Microsoft Windows Libarchive是美国微软（Microsoft）公司的一个用于读取和读取的 C 库和命令行工具。 Microsoft Windows Libarchive存在安全漏洞。攻击者利用该漏洞可以远程执行代码。以下产品和版本受到影响：Windows 10 Version 1809 for 32-bit Systems,Windows 10 Version 1809 for x64-based Systems,Windows 10 Version 1809 for ARM64-based Systems,Windows Server 2019,Windows Server 2019 (Server Core installation),Windows Server 2022,Windows Server 2022 (Server Core installation),Windows 11 version 21H2 for x64-based Systems,Windows 11 version 21H2 for ARM64-based Systems,Windows 10 Version 21H2 for 32-bit Systems,Windows 10 Version 21H2 for ARM64-based Systems,Windows 10 Version 21H2 for x64-based Systems,Windows 11 Version 22H2 for ARM64-based Systems,Windows 11 Version 22H2 for x64-based Systems,Windows 10 Version 22H2 for x64-based Systems,Windows 10 Version 22H2 for ARM64-based Systems,Windows 10 Version 22H2 for 32-bit Systems,Windows 11 Version 23H2 for ARM64-based Systems,Windows 11 Version 23H2 for x64-based Systems,Windows Server 2022, 23H2 Edition (Server Core installation)。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-21145</b></summary>
  Name: Oracle Java SE 安全漏洞(CVE-2024-21145)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-07-17 15:15:00
  Describe: Oracle Java SE是美国甲骨文（Oracle）公司的一款用于开发和部署桌面、服务器以及嵌入设备和实时环境中的Java应用程序。 Oracle Java SE 的 Oracle GraalVM for JDK 和 Oracle GraalVM Enterprise Edition存在安全漏洞。攻击者利用该漏洞可以更新、插入或删除可访问的数据。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-33602</b></summary>
  Name: glibc 安全漏洞(CVE-2024-33602)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-05-07 12:15:00
  Describe: glibc（GNU C Library）是GNU计划所实现的C标准库。 glibc 存在安全漏洞，该漏洞源于addgetnetgrentX 中的缓冲区大小调整代码假定所有字符串指针都指向提供的缓冲区，这可能会导致内存损坏及服务崩溃。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-33600</b></summary>
  Name: glibc 安全漏洞(CVE-2024-33600)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-05-07 12:15:00
  Describe: glibc（GNU C Library）是GNU计划所实现的C标准库。 glibc 存在安全漏洞，该漏洞源于缓存插入失败后，addgetnetgrentX 尝试发送不存在的响应，可能会导致空指针取消引用，从而导致服务崩溃。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-33599</b></summary>
  Name: glibc 安全漏洞(CVE-2024-33599)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-05-07 12:15:00
  Describe: glibc（GNU C Library）是GNU计划所实现的C标准库。 glibc 存在缓冲区溢出漏洞，当Name Service Cache Daemon（nscd）的固定大小缓存耗尽时，后续客户端对网络组数据的请求可能会导致基于堆栈的缓冲区溢出。攻击者可以利用该漏洞获取敏感信息，进行DoS攻击甚至远程执行任意代码。

具体影响版本：
Red Hat Enterprise Linux 7 < glibc-2.17-326.el7_9.3
Red Hat Enterprise Linux 8 < glibc-2.28-251.el8_10.2
Red Hat Enterprise Linux 9 < glibc-2.34-100.el9_4.2
ubuntu 16.04 LTS < 2.23-0ubuntu11.3+esm7
ubuntu 18.04 LTS < 2.27-3ubuntu1.6+esm3
ubuntu 20.04 LTS < 2.31-0ubuntu9.16
ubuntu 22.04 LTS < 2.35-0ubuntu3.8
ubuntu 24.04 LTS < 2.39-0ubuntu8.2<p>
  DefenseSolution: 官方已发布漏洞补丁及修复版本，请评估业务是否受影响后，酌情升级至安全版本。【备注】：建议您在升级前做好数据备份工作，避免出现意外。https://ubuntu.com/security/CVE-2024-33599https://access.redhat.com/security/cve/CVE-2024-33599<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-39615</b></summary>
  Name: libxml2 缓冲区错误漏洞(CVE-2023-39615)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-08-30 09:15:00
  Describe: libxml2是开源的一个用来解析XML文档的函数库。它用C语言写成，并且能为多种语言所调用，例如C语言，C++，XSH。 libxml2 v2.11.0版本存在缓冲区错误漏洞，该漏洞源于libxml2/SAX2.c 中的 xmlSAX2StartElement() 函数包含全局缓冲区溢出，允许攻击者通过提供精心设计的 XML 文件来导致拒绝服务 (DoS)。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-45322</b></summary>
  Name: libxml2 资源管理错误漏洞(CVE-2023-45322)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-10-07 14:15:00
  Describe: libxml2是开源的一个用来解析XML文档的函数库。它用C语言写成，并且能为多种语言所调用，例如C语言，C++，XSH。 libxml2 2.11.5及之前版本存在安全漏洞，该漏洞源于存在释放后重用漏洞。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-21503</b></summary>
  Name: black 安全漏洞(CVE-2024-21503)(CVE-2024-21503)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-03-19 21:15:00
  Describe: Black是一个 Python 代码格式化程序。 black 24.3.0 之前版本存在安全漏洞，该漏洞源于 strings.py 文件中的lines_with_leading_tabs_expanded 函数容易受到拒绝服务攻击，攻击者利用该漏洞可以通过制作恶意输入导致拒绝服务。<p>
  DefenseSolution: 建议受漏洞影响的用户及时升级组件到24.3.0或更高版本修复该漏洞。参考链接：https://github.com/psf/black/releases/tag/24.3.0<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-47627</b></summary>
  Name: aiohttp 安全漏洞(CVE-2023-47627)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-11-15 13:15:00
  Describe: aiohttp是一个开源的用于 asyncio 和 Python 的异步 HTTP 客户端/服务器框架。 aiohttp 3.8.6之前版本存在安全漏洞，该漏洞源于 HTTP 解析器在标头解析方面存在许多问题，可能导致请求走私。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-49082</b></summary>
  Name: aiohttp 注入漏洞(CVE-2023-49082)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-11-30 12:15:00
  Describe: aiohttp是一个开源的用于 asyncio 和 Python 的异步 HTTP 客户端/服务器框架。 aiohttp 3.9.0之前版本存在注入漏洞，该漏洞源于不正确的验证使攻击者可以修改 HTTP 请求（例如插入新标头），甚至在攻击者控制 HTTP 方法的情况下可以创建新的 HTTP 请求。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-49081</b></summary>
  Name: aiohttp 安全漏洞(CVE-2023-49081)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-11-30 23:15:00
  Describe: aiohttp是一个开源的用于 asyncio 和 Python 的异步 HTTP 客户端/服务器框架。 aiohttp 3.9.0之前版本存在安全漏洞，该漏洞源于不正确的验证使攻击者可以修改HTTP 请求或在攻击者控制HTTP 版本的情况下创建新的HTTP 请求。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-23829</b></summary>
  Name: aiohttp 环境问题漏洞(CVE-2024-23829)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-01-30 15:15:00
  Describe: aiohttp是一个开源的用于 asyncio 和 Python 的异步 HTTP 客户端/服务器框架。 aiohttp 3.9.2之前版本存在环境问题漏洞，该漏洞源于HTTP 解析器对于分隔符处理过于宽松，有助于请求走私。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-41419</b></summary>
  Name: Gevent 安全漏洞(CVE-2023-41419)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-09-26 04:15:00
  Describe: gevent是gevent开源的一个 Python 库。 Gevent 23.9.1之前版本存在安全漏洞。远程攻击者利用该漏洞通过特制的脚本将权限升级。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-46136</b></summary>
  Name: Pallets Werkzeug 缓冲区错误漏洞(CVE-2023-46136)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-10-26 10:17:00
  Describe: Pallets Werkzeug是一款WSGI Web应用程序库。 Pallets Werkzeug 3.0.1之前版本存在安全漏洞，该漏洞源于允许攻击者通过将精心设计的多部分数据发送导致拒绝服务。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-47175</b></summary>
  Name: cups 输入验证错误漏洞(CVE-2024-47175)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-09-27 14:15:00
  Describe: cups是cups开源的一个类 Unix 操作系统的组合式印刷系统。 cups存在输入验证错误漏洞，该漏洞源于libppd的函数ppdCreatePPDFromIPP2在创建 PPD 缓冲区时不会清理 IPP 属性。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2021-29921</b></summary>
  Name: Python 安全漏洞(CVE-2021-29921)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2021-05-07 05:15:00
  Describe: Python是Python基金会的一套开源的、面向对象的程序设计语言。该语言具有可扩展、支持模块和包、支持多种平台等特点。 Python stdlib ipaddress 3.10及以下版本存在安全漏洞，该漏洞允许未经验证的远程攻击者对许多依赖于Python stdlib ipaddress的程序执行SSRF、RFI和LFI攻击。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2021-36976</b></summary>
  Name: libarchive 资源管理错误漏洞(CVE-2021-36976)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2021-07-20 23:15:00
  Describe: libarchive是一款多格式存档和压缩库。 Libarchive 存在资源管理错误漏洞，目前暂无该漏洞信息，请随时关注CNNVD或厂商公告。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2022-26280</b></summary>
  Name: libarchive 缓冲区错误漏洞(CVE-2022-26280)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2022-03-29 14:15:00
  Describe: libarchive是一款多格式存档和压缩库。 Libarchive v3.6.0存在安全漏洞，该漏洞源于组件 zipx_lzma_alone_init 的越界读取。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-25062</b></summary>
  Name: libxml2 安全漏洞(CVE-2024-25062)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-02-05 08:15:00
  Describe: libxml2是开源的一个用来解析XML文档的函数库。它用C语言写成，并且能为多种语言所调用，例如C语言，C++，XSH。 libxml2 2.11.7 版本之前和 2.12.5 版本之前的 2.12.x 版本存在安全漏洞，该漏洞源于当使用启用了 DTD 验证和 XInclude 扩展的 XML Reader 接口时，处理精心设计的 XML 文档可能会导致 xmlValidatePopElement 释放后重用。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-24806</b></summary>
  Name: libuv 代码问题漏洞(CVE-2024-24806)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-02-08 14:15:00
  Describe: libuv是一个nodejs的跨平台异步IO库。该平台用于抽象 Windows 的 IOCP 及 Unix 的 libev。目前支持的特性有非阻塞；TCP 套接字 ；非阻塞命名管道 ；UDP； 定时器 ；子进程生成；实现异步 DNS ；异步文件系统；正在运行程序路径查找； 线程池调度；TTY控制的ANSI转义代码；文件系统事件；进程间的 IPC 与套接字共享。 libuv 1.48.0之前版本存在代码问题漏洞，该漏洞源于允许攻击者制作解析为非预期IP地址的有效载荷，从而绕过开发人员检查，可能会受到服务器端请求伪造(SSRF)攻击。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-50782</b></summary>
  Name: python-cryptography 安全漏洞(CVE-2023-50782)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-02-06 13:15:00
  Describe: python-cryptography是Cryptographic团队的一个应用于加密的 Python 代码库。 python-cryptography存在安全漏洞。攻击者利用该漏洞可以获取敏感信息。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-52425</b></summary>
  Name: libexpat 安全漏洞(CVE-2023-52425)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-02-05 12:15:00
  Describe: libexpat是一款使用C语言编写的流式XML解析器。 libexpat 2.5.0 版本及之前版本存在安全漏洞，该漏洞源于在需要多次缓冲区填充的大型令牌的情况下，需要进行许多完整的重新解析。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-6516</b></summary>
  Name: ISC BIND 安全漏洞(CVE-2023-6516)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-02-14 06:15:00
  Describe: ISC BIND是美国ISC公司的一套实现了DNS协议的开源软件。 ISC BIND 存在安全漏洞，该漏洞源于特定的递归查询模式可能会导致内存不足。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-5517</b></summary>
  Name: bind 安全漏洞(CVE-2023-5517)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-02-14 06:15:00
  Describe: 配置了"nxdomain-redirect <domain>;"并且解析器接收到RFC 1918地址的PTR查询，通常会返回一个权威的NXDOMAIN响应时，该漏洞会导致BIND 9版本9.12.0至9.16.45、9.18.0至9.18.21、9.19.0至9.19.19、9.16.8-S1至9.16.45-S1以及9.18.11-S1至9.18.21-S1受到影响。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-5679</b></summary>
  Name: bind 安全漏洞(CVE-2023-5679)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-02-14 06:15:00
  Describe: 当启用这两个功能时，DNS64 和serve-stale 之间的不良交互可能会导致“named”在递归解析期间崩溃并出现断言失败。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-4408</b></summary>
  Name: bind 安全漏洞(CVE-2023-4408)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-02-14 06:15:00
  Describe: “named”中的DNS消息解析代码包括计算复杂度过高的部分。它不会对典型的 DNS 流量造成问题，但精心设计的查询和响应可能会利用此缺陷在受影响的“命名”实例上造成过多的 CPU 负载。此问题会影响权威服务器和递归解析器。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-52323</b></summary>
  Name: PyCryptodome 安全漏洞(CVE-2023-52323)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-01-05 20:15:00
  Describe: PyCryptodome是Helder Eijs个人开发者的一个独立的 Python 低级加密原语包。 PyCryptodome 3.19.1之前版本存在安全漏洞，该漏洞源于OAEP解密的侧通道泄漏。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-20919</b></summary>
  Name: Oracle Java SE 安全漏洞(CVE-2024-20919)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-02-17 18:15:00
  Describe: Oracle Java SE是美国甲骨文（Oracle）公司的一款用于开发和部署桌面、服务器以及嵌入设备和实时环境中的Java应用程序。 Oracle Java SE 存在安全漏洞。该漏洞允许未经身份验证的攻击者通过多种协议进行网络访问。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-20945</b></summary>
  Name: Oracle Java SE 安全漏洞(CVE-2024-20945)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-02-17 18:15:00
  Describe: Oracle Java SE是美国甲骨文（Oracle）公司的一款用于开发和部署桌面、服务器以及嵌入设备和实时环境中的Java应用程序。 Oracle Java SE 存在安全漏洞。该漏洞攻击者对关键数据的未经授权的访问或对所有 Oracle Java SE、Oracle GraalVM for JDK、Oracle GraalVM Enterprise Edition 可访问数据的完全访问。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-20921</b></summary>
  Name: Oracle Java SE 安全漏洞(CVE-2024-20921)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-02-17 18:15:00
  Describe: Oracle Java SE是美国甲骨文（Oracle）公司的一款用于开发和部署桌面、服务器以及嵌入设备和实时环境中的Java应用程序。 Oracle Java SE 存在安全漏洞。该漏洞允许未经身份验证的攻击者通过多种协议进行网络访问。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-0743</b></summary>
  Name: Mozilla Firefox 安全漏洞(CVE-2024-0743)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-01-24 06:15:00
  Describe: Mozilla Firefox是美国Mozilla基金会的一款开源Web浏览器。 Mozilla Firefox 存在安全漏洞，该漏洞源于 TLS 握手代码中未经检查的返回值可能会导致潜在的可利用崩溃。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-22195</b></summary>
  Name: Jinja 跨站脚本漏洞(CVE-2024-22195)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-01-11 19:15:00
  Describe: Pallets Jinja是一款使用Python语言编写的模板引擎。 Jinja 3.1.3之前版本存在安全漏洞，该漏洞源于存在跨站脚本（XSS）漏洞。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-22081</b></summary>
  Name: Oracle Java SE 安全漏洞(CVE-2023-22081)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-10-18 14:15:00
  Describe: Oracle Java SE是美国甲骨文（Oracle）公司的一款用于开发和部署桌面、服务器以及嵌入设备和实时环境中的Java应用程序。 Oracle Java SE 的 Oracle Java SE 8u381 版本，8u381-perf 版本，11.0.20 版本，17.0.8 版本和 20.0.2版本，Oracle GraalVM for JDK 17.0.8 版本和 20.0.2 版本存在安全漏洞，该漏洞源于允许未经身份验证的攻击者通过 HTTPS 进行网络访问来危害 Oracle Java SE、Oracle GraalVM for JDK。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-20926</b></summary>
  Name: Oracle Java SE和Oracle GraalVM 安全漏洞(CVE-2024-20926)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-01-17 14:15:00
  Describe: Vulnerability in the Oracle Java SE, Oracle GraalVM for JDK, Oracle GraalVM Enterprise Edition product of Oracle Java SE (component: Scripting).  Supported versions that are affected are Oracle Java SE: 8u391, 8u391-perf, 11.0.21; Oracle GraalVM for JDK: 17.0.9; Oracle GraalVM Enterprise Edition: 20.3.12, 21.3.8 and  22.3.4. Difficult to exploit vulnerability allows unauthenticated attacker with network access via multiple protocols to compromise Oracle Java SE, Oracle GraalVM for JDK, Oracle GraalVM Enterprise Edition.  Successful attacks of this vulnerability can result in  unauthorized access to critical data or complete access to all Oracle Java SE, Oracle GraalVM for JDK, Oracle GraalVM Enterprise Edition accessible data. Note: This vulnerability can be exploited by using APIs in the specified Component, e.g., through a web service which supplies data to the APIs. This vulnerability also applies to Java deployments, typically in clients running sandboxed Java Web Start applications or sandboxed Java applets, that load and run untrusted code (e.g., code that comes from the internet) and rely on the Java sandbox for security.<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-20952</b></summary>
  Name: Oracle部分产品 安全漏洞(CVE-2024-20952)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-01-17 14:15:00
  Describe: Vulnerability in the Oracle Java SE, Oracle GraalVM for JDK, Oracle GraalVM Enterprise Edition product of Oracle Java SE (component: Security).  Supported versions that are affected are Oracle Java SE: 8u391, 8u391-perf, 11.0.21, 17.0.9, 21.0.1; Oracle GraalVM for JDK: 17.0.9, 21.0.1; Oracle GraalVM Enterprise Edition: 20.3.12, 21.3.8 and  22.3.4. Difficult to exploit vulnerability allows unauthenticated attacker with network access via multiple protocols to compromise Oracle Java SE, Oracle GraalVM for JDK, Oracle GraalVM Enterprise Edition.  Successful attacks of this vulnerability can result in  unauthorized creation, deletion or modification access to critical data or all Oracle Java SE, Oracle GraalVM for JDK, Oracle GraalVM Enterprise Edition accessible data as well as  unauthorized access to critical data or complete access to all Oracle Java SE, Oracle GraalVM for JDK, Oracle GraalVM Enterprise Edition accessible data. Note: This vulnerability applies to Java deployments, typically in clients running sandboxed Java Web Start applications or sandboxed Java applets, that load and run untrusted code (e.g., code that comes from the internet) and rely on the Java sandbox for security. This vulnerability does not apply to Java deployments, typically in servers, that load and run only trusted code (e.g., code installed by an administrator).<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-20918</b></summary>
  Name: Oracle部分产品 安全漏洞(CVE-2024-20918)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2024-01-17 14:15:00
  Describe: Vulnerability in the Oracle Java SE, Oracle GraalVM for JDK, Oracle GraalVM Enterprise Edition product of Oracle Java SE (component: Hotspot).  Supported versions that are affected are Oracle Java SE: 8u391, 8u391-perf, 11.0.21, 17.0.9, 21.0.1; Oracle GraalVM for JDK: 17.0.9, 21.0.1; Oracle GraalVM Enterprise Edition: 20.3.12, 21.3.8 and  22.3.4. Difficult to exploit vulnerability allows unauthenticated attacker with network access via multiple protocols to compromise Oracle Java SE, Oracle GraalVM for JDK, Oracle GraalVM Enterprise Edition.  Successful attacks of this vulnerability can result in  unauthorized creation, deletion or modification access to critical data or all Oracle Java SE, Oracle GraalVM for JDK, Oracle GraalVM Enterprise Edition accessible data as well as  unauthorized access to critical data or complete access to all Oracle Java SE, Oracle GraalVM for JDK, Oracle GraalVM Enterprise Edition accessible data. Note: This vulnerability can be exploited by using APIs in the specified Component, e.g., through a web service which supplies data to the APIs. This vulnerability also applies to Java deployments, typically in clients running sandboxed Java Web Start applications or sandboxed Java applets, that load and run untrusted code (e.g., code that comes from the internet) and rely on the Java sandbox for security.<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-22067</b></summary>
  Name: Oracle Java SE 安全漏洞(CVE-2023-22067)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-10-18 14:15:00
  Describe: Oracle Java SE是美国甲骨文（Oracle）公司的一款用于开发和部署桌面、服务器以及嵌入设备和实时环境中的Java应用程序。 Oracle Java SE 8u381 版本和 8u381-perf 版本存在安全漏洞，该漏洞源于允许未经身份验证的攻击者通过 CORBA 进行网络访问来破坏 Oracle Java SE。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-7104</b></summary>
  Name: SQLite 安全漏洞(CVE-2023-7104)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-12-30 02:15:00
  Describe: SQLite是一款轻型的数据库，是遵守ACID的关系型数据库管理系统。 SQLite 3.43.0及之前版本存在安全漏洞，该漏洞源于文件ext/session/sqlite3session.c的函数sessionReadRecord会导致基于堆的缓冲区溢出。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-48795</b></summary>
  Name: OpenSSH 安全漏洞(CVE-2023-48795)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-12-19 08:15:00
  Describe: OpenSSH（OpenBSD Secure Shell）是加拿大OpenBSD计划组的一套用于安全访问远程计算机的连接工具。该工具是SSH协议的开源实现，支持对所有的传输进行加密，可有效阻止窃听、连接劫持以及其他网络级的攻击。 OpenSSH 9.6之前版本存在安全漏洞，该漏洞源于允许远程攻击者绕过完整性检查，从而省略某些数据包。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-38472</b></summary>
  Name: Avahi 安全漏洞(CVE-2023-38472)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-11-03 07:15:00
  Describe: Avahi是一套用于Linux的本地服务发现工具。 Avahi 存在安全漏洞，该漏洞源于avahi_rdata_parse()函数中存在断言失败情况。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-38471</b></summary>
  Name: Avahi 安全漏洞(CVE-2023-38471)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-11-03 07:15:00
  Describe: Avahi是一套用于Linux的本地服务发现工具。 Avahi 存在安全漏洞，该漏洞源于dbus_set_host_name 函数中存在断言失败情况。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-38473</b></summary>
  Name: Avahi 安全漏洞(CVE-2023-38473)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-11-03 08:15:00
  Describe: Avahi是一套用于Linux的本地服务发现工具。 Avahi 存在安全漏洞，该漏洞源于avahi_alternative_host_name()函数中存在断言失败情况。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-38470</b></summary>
  Name: Avahi 安全漏洞(CVE-2023-38470)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-11-03 07:15:00
  Describe: Avahi是一套用于Linux的本地服务发现工具。 Avahi 存在安全漏洞，该漏洞源于avahi_escape_label() 函数中存在断言失败情况。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-38469</b></summary>
  Name: Avahi 安全漏洞(CVE-2023-38469)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-11-03 07:15:00
  Describe: Avahi是一套用于Linux的本地服务发现工具。 Avahi 存在安全漏洞，该漏洞源于avahi_dns_packet_append_record 中存在断言失败情况。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-49083</b></summary>
  Name: Python cryptography 代码问题漏洞(CVE-2023-49083)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-11-30 11:15:00
  Describe: Python是Python基金会的一套开源的、面向对象的程序设计语言。该语言具有可扩展、支持模块和包、支持多种平台等特点。 Python cryptography 3.1到 41.0.6版本存在代码问题漏洞，该漏洞源于加载 PKCS7 证书时可能会导致空指针取消引用和段错误。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-43804</b></summary>
  Name: urllib3 信息泄露漏洞(CVE-2023-43804)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-10-05 09:15:00
  Describe: urllib3是一款Python HTTP库。该产品具有线程安全连接池、文件发布支持等。 urllib3存在信息泄露漏洞，该漏洞源于在跨源重定向期间不会剥离Cookie请求标头，导致HTTP重定向将信息泄漏到其他源。受影响的产品和版本：urllib3 2至2.0.5版本，1.26.16及之前版本。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-45803</b></summary>
  Name: urllib3 信息泄露漏洞(CVE-2023-45803)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-10-18 12:15:00
  Describe: urllib3是一款Python HTTP库。该产品具有线程安全连接池、文件发布支持等。 urllib3存在安全漏洞，该漏洞源于从303状态更改请求方法重定向到GET后不会删除请求正文。受影响的产品和版本：urllib3 2至2.0.6版本，1.26.17及之前版本。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-22084</b></summary>
  Name: Oracle MySQL Server 安全漏洞(CVE-2023-22084)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-10-18 14:15:00
  Describe: Oracle MySQL Server是美国甲骨文（Oracle）公司的一款关系型数据库。 Oracle MySQL Server 5.7.43 版本之前, 8.0.34 版本和 8.1.0 版本存在安全漏洞，该漏洞源于允许高权限攻击者通过多种协议进行网络访问来危害 MySQL 服务器。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-32665</b></summary>
  Name: glib2 代码问题漏洞(CVE-2023-32665)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-09-15 12:15:00
  Describe: glib2是GNOME项目的一个通用的、可移植的实用程序库。提供了许多有用的数据类型、宏、类型转换、字符串实用程序、文件实用程序、主循环抽象等。 glib2 存在安全漏洞， 该漏洞源于 GVariant 反序列化与非正常数据的规范不匹配。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-32611</b></summary>
  Name: glib2 资源管理错误漏洞(CVE-2023-32611)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-09-15 12:15:00
  Describe: glib2是GNOME项目的一个通用的、可移植的实用程序库。提供了许多有用的数据类型、宏、类型转换、字符串实用程序、文件实用程序、主循环抽象等。 glib2 存在安全漏洞， 该漏洞源于对于某些非正常输入，g_variant_byteswap() 可能需要很长时间处理，攻击者利用该漏洞可以进行 DoS 攻击。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-29499</b></summary>
  Name: glib2 资源管理错误漏洞(CVE-2023-29499)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-09-15 12:15:00
  Describe: glib2是GNOME项目的一个通用的、可移植的实用程序库。提供了许多有用的数据类型、宏、类型转换、字符串实用程序、文件实用程序、主循环抽象等。 glib2 存在安全漏洞，攻击者利用该漏洞可以导致 GLib 崩溃。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2020-22218</b></summary>
  Name: libssh2 缓冲区错误漏洞(CVE-2020-22218)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-08-23 11:16:00
  Describe: libssh2是一款实现SSH2协议的客户端C库，它能够执行远程命令、文件传输，同时为远程的程序提供安全的传输通道。 libssh 2 1.10.0版本存在安全漏洞，该漏洞源于函数 _libssh2_packet_add存在安全漏洞。攻击者可利用该漏洞访问越界内存。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-3341</b></summary>
  Name: ISC BIND 缓冲区错误漏洞(CVE-2023-3341)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-09-21 05:15:00
  Describe: ISC BIND是美国ISC公司的一套实现了DNS协议的开源软件。 ISC BIND 9 9.2.0 到 9.16.43、9.18.0 到 9.18.18、9.19.0 到 9.19.16、9.9.3-S1 到 9.16.43-S1 以及 9.18.0-S1 到 9.18 .18-S1版本存在安全漏洞，该漏洞源于处理发送到named的控制通道消息的代码在数据包解析期间递归地调用某些函数，但递归深度仅受最大接受数据包大小的限制，这可能导致数据包解析代码耗尽可用的堆栈内存，导致named意外终止。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-37920</b></summary>
  Name: Certifi 数据伪造问题漏洞(CVE-2023-37920)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-07-26 05:15:00
  Describe: Certifi是Certifi开源的一个 Python SSL 证书。 Certifi 2023.07.22之前版本存在数据伪造问题漏洞，该漏洞源于e-Tugra的根证书存在安全漏洞。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-4911</b></summary>
  Name: Glibc ld.so本地权限提升漏洞(CVE-2023-4911)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-10-04 02:15:00
  Describe: A buffer overflow was discovered in the GNU C Library's dynamic loader ld.so while processing the GLIBC_TUNABLES environment variable. This issue could allow a local attacker to use maliciously crafted GLIBC_TUNABLES environment variables when launching binaries with SUID permission to execute code with elevated privileges.<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-40217</b></summary>
  Name: Python 安全漏洞(CVE-2023-40217)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-08-25 17:15:00
  Describe: Python是Python基金会的一套开源的、面向对象的程序设计语言。该语言具有可扩展、支持模块和包、支持多种平台等特点。 Python 存在安全漏洞，该漏洞源于在某种情况下使用socket可以造成信息泄露。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-38325</b></summary>
  Name: python-cryptography 信任管理问题漏洞(CVE-2023-38325)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-07-15 12:15:00
  Describe: python-cryptography是Cryptographic团队的一个应用于加密的 Python 代码库。 python-cryptography 41.0.2之前版本存在安全漏洞，该漏洞源于会错误地处理具有关键选项的 SSH 证书。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-38408</b></summary>
  Name: OpenSSH 代码问题漏洞(CVE-2023-38408)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-07-20 19:15:00
  Describe: OpenSSH（OpenBSD Secure Shell）是加拿大OpenBSD计划组的一套用于安全访问远程计算机的连接工具。该工具是SSH协议的开源实现，支持对所有的传输进行加密，可有效阻止窃听、连接劫持以及其他网络级的攻击。 OpenSSH 9.3p2之前版本存在安全漏洞，该漏洞源于ssh-agent的PKCS11功能存在安全问题。攻击者可利用该漏洞执行远程代码。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-37276</b></summary>
  Name: aiohttp 环境问题漏洞(CVE-2023-37276)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-07-20 12:15:00
  Describe: aiohttp是一个开源的用于 asyncio 和 Python 的异步 HTTP 客户端/服务器框架。 aiohttp v3.8.4及之前版本存在环境问题漏洞，该漏洞源于容易通过llhttp HTTP请求解析器进行HTTP请求走私。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-2603</b></summary>
  Name: libcap 输入验证错误漏洞(CVE-2023-2603)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-06-07 12:15:00
  Describe: libcap是Michael Kerrisk个人开发者的一个网络数据包捕获函数包。 libcap存在安全漏洞，该漏洞源于输入的字符串接近4GiB，则可能导致整数溢出。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-2602</b></summary>
  Name: libcap 安全漏洞(CVE-2023-2602)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-06-07 12:15:00
  Describe: libcap是Michael Kerrisk个人开发者的一个网络数据包捕获函数包。 libcap存在安全漏洞。攻击者利用该漏洞可以耗尽进程内存。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2022-42919</b></summary>
  Name: Python 安全漏洞（CVE-2022-42919）<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2022-11-07 16:15:00
  Describe: Python是Python基金会的一套开源的、面向对象的程序设计语言。该语言具有可扩展、支持模块和包、支持多种平台等特点。 Python 存在安全漏洞，该漏洞源于 Python multiprocessing 库在 Linux 上与 forkserver 启动方法一起使用时，允许从同一机器本地网络命名空间中的任何用户反序列化 Python pickle，这在许多系统配置中意味着同一机器上的任何用户。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-24329</b></summary>
  Name: Python urllib.parse 安全特性绕过漏洞（CVE-2023-24329）<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-02-18 07:15:00
  Describe: Python是Python基金会的一套开源的、面向对象的程序设计语言。该语言具有可扩展、支持模块和包、支持多种平台等特点。
Python 3.11之前版本存在安全漏洞，该漏洞源于允许攻击者通过提供以空白字符开头的URL来绕过黑名单。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-27043</b></summary>
  Name: Python 输入验证错误漏洞(CVE-2023-27043)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-04-19 16:15:00
  Describe: Python是Python基金会的一套开源的、面向对象的程序设计语言。该语言具有可扩展、支持模块和包、支持多种平台等特点。 Python 2.7.18之前版本、3.x版本至3.11版本存在输入验证错误漏洞，该漏洞源于电子邮件模块错误地解析包含特殊字符的电子邮件地址。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-30608</b></summary>
  Name: sqlparse 拒绝服务漏洞(CVE-2023-30608)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-04-19 14:15:00
  Describe: sqlparse是 Python 的非验证 SQL 解析器。它提供对 SQL 语句的解析、拆分和格式化的支持。 sqlparse 0.1.15版本及之后版本存在安全漏洞。攻击者利用该漏洞导致系统拒绝服务。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2021-28861</b></summary>
  Name: Python 输入验证错误漏洞(CVE-2021-28861)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2022-08-23 17:15:00
  Describe: Python是Python基金会的一套开源的、面向对象的程序设计语言。该语言具有可扩展、支持模块和包、支持多种平台等特点。 Python 3.x系列版本中 3.10之前版本存在输入验证错误漏洞，该漏洞源于在 lib/http/server.py 中存在一个开放重定向漏洞，因为没有针对 URI 路径开头的多个 (/) 的保护，这可能导致信息泄露。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2021-41617</b></summary>
  Name: OpenSSH权限提升漏洞（CVE-2021-41617）<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2021-09-27 11:15:00
  Describe: OpenSSH（OpenBSD Secure Shell）是Openbsd计划组的一套用于安全访问远程计算机的连接工具。该工具是SSH协议的开源实现，支持对所有的传输进行加密，可有效阻止窃听、连接劫持以及其他网络级的攻击。 
OpenSSH存在安全漏洞。该漏洞源于允许权限提升，因为补充组未按预期初始化。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2022-36227</b></summary>
  Name: libarchive 代码问题漏洞(CVE-2022-36227)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2022-11-22 18:15:00
  Describe: libarchive是一款多格式存档和压缩库。 libarchive 3.6.1版本存在代码问题漏洞，该漏洞源于在调用calloc函数后不会检查错误，如果函数失败，calloc函数会返回NULL指针，从而导致NULL指针取消引用。攻击者利用该漏洞可以执行任意代码。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2021-4189</b></summary>
  Name: Python 代码问题漏洞(CVE-2021-4189)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2022-08-25 08:15:00
  Describe: Python是Python基金会的一套开源的、面向对象的程序设计语言。该语言具有可扩展、支持模块和包、支持多种平台等特点。Proto是开源的一个用于创建对象的可扩展程序代码模板。 python 存在代码问题漏洞，该漏洞源于在 Python2.7 中发现了一个缺陷，特别是在 PASV（被动）模式下使用 FTP（文件传输协议）客户端库时。缺陷在于默认情况下 FTP 客户端如何信任来自 PASV 响应的主机。攻击者可以利用此漏洞设置恶意 FTP 服务器，该服务器可以欺骗 FTP 客户端连接回给定的 IP 地址和端口。这可能导致 FTP 客户端扫描端口，否则这些端口是不可能的。ftplib 现在不再使用返回的地址，而是使用我们已经连接到的 IP 地址。对于想要旧行为的极少数用户，请将 `ftplib.FTP` 实例上的 `trust_server_pasv_ipv4_address` 属性设置为 True。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2021-3426</b></summary>
  Name: Python 路径遍历漏洞(CVE-2021-3426)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2021-05-21 05:15:00
  Describe: Python是Python基金会的一套开源的、面向对象的程序设计语言。该语言具有可扩展、支持模块和包、支持多种平台等特点。 Python 存在路径遍历漏洞，该漏洞允许通过pydoc公开信息。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2021-3737</b></summary>
  Name: SUSE Linux Enterprise Server 代码问题漏洞(CVE-2021-3737)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2022-03-05 11:15:00
  Describe: SUSE Linux Enterprise Server是德国SUSE公司的一套企业服务器版Linux操作系统。 SUSE Linux Enterprise Server 中存在代码问题漏洞，该漏洞源于产品未能正确处理服务响应。攻击者可通过该漏洞导致拒绝服务。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2016-3709</b></summary>
  Name: libxml2 跨站脚本漏洞(CVE-2016-3709)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2022-07-29 09:15:00
  Describe: libxml2是开源的一个用来解析XML文档的函数库。它用C语言写成，并且能为多种语言所调用，例如C语言，C++，XSH。 libxml2 存在安全漏洞，该漏洞源于提交960f0e2后libxml中可能存在跨站脚本漏洞。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2022-45061</b></summary>
  Name: Python 资源管理错误漏洞(CVE-2022-45061)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2022-11-09 23:15:00
  Describe: Python是Python基金会的一套开源的、面向对象的程序设计语言。该语言具有可扩展、支持模块和包、支持多种平台等特点。 Python 3.11.1之前版本存在资源管理错误漏洞，该漏洞源于在处理IDNA（RFC 3490）解码器的一些输入时，路径中存在不必要的二次算法。攻击者利用该漏洞引发过度的CPU消耗。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2020-10735</b></summary>
  Name: Python 代码问题漏洞(CVE-2020-10735)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2022-09-10 06:15:00
  Describe: Python是Python基金会的一套开源的、面向对象的程序设计语言。该语言具有可扩展、支持模块和包、支持多种平台等特点。 Python 存在安全漏洞，攻击者利用该漏洞可以通过大整数转换触发 Python Core 的过载，以触发拒绝服务。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2021-3733</b></summary>
  Name: Python 资源管理错误漏洞(CVE-2021-3733)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2022-03-11 09:42:00
  Describe: Python是Python基金会的一套开源的、面向对象的程序设计语言。该语言具有可扩展、支持模块和包、支持多种平台等特点。 python urllib的AbstractBasicAuthHandler类中存在资源管理错误漏洞，该漏洞源于产品中为能正确处理RCFS（正则表达式拒绝服务）。攻击者可通过该漏洞导致拒绝服务。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-1981</b></summary>
  Name: Avahi 资源管理错误漏洞(CVE-2023-1981)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2023-05-27 10:15:00
  Describe: Avahi是一套用于Linux的本地服务发现工具。 Avahi存在安全漏洞，该漏洞源于 avahi-daemon 进程可能在 DBus 消息总线上崩溃。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2021-36690</b></summary>
  Name: Sqlite 缓冲区错误漏洞(CVE-2021-36690)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2021-08-25 06:15:00
  Describe: Sqlite是一款轻型的数据库，是遵守ACID的关系型数据库管理系统。 SQLite sqlite3 3.36.0存在缓冲区错误漏洞，该漏洞源于idxGetTableInfo函数存在分段故障漏洞。攻击者可以通过特制的SQL查询导致拒绝服务。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2022-2309</b></summary>
  Name: lxml 和 libxml2 代码问题漏洞(CVE-2022-2309)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2022-07-06 02:15:00
  Describe: lxml是lxml个人开发者的一个可与Python交互用于定位Html中元素的软件。libxml2是开源的一个用来解析XML文档的函数库。它用C语言写成，并且能为多种语言所调用，例如C语言，C++，XSH。 lxml和libxml2 2.9.10版本至2.9.14版本存在代码问题漏洞。攻击者利用该漏洞通过伪造的输入数据触发崩溃。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2022-40897</b></summary>
  Name: Python 安全漏洞(CVE-2022-40897)<p>
  CategoryType: SYSTEM<p>
  Level: <p>
  SubmitTime: 2022-12-23 16:15:00
  Describe: Python是Python基金会的一套开源的、面向对象的程序设计语言。该语言具有可扩展、支持模块和包、支持多种平台等特点。 Python Python Packaging Authority (PyPA) setuptools 65.3.0版本及之前版本存在安全漏洞。攻击者利用该漏洞通过特制的HTML包或自定义PackageIndex页面导致拒绝服务。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2021-46848</b></summary>
  Name: GNU Libtasn1 拒绝服务漏洞(CVE-2021-46848)<p>
  CategoryType: WEB<p>
  Level: <p>
  SubmitTime: 2022-10-25 06:15:00
  Describe: Libtasn1是美国GNU社区的一个 GnuTLS、p11-kit 和其他一些软件包使用的 ASN.1 库。 
GNU Libtasn1 4.19.0之前的版本存在缓冲区错误漏洞，该漏洞源于其ETYPE_OK数组大小检查影响asn1_encode_simple_der。<p>
  DefenseSolution: 建议受影响的用户更新GNU Libtasn到4.19.0及以上版本修复漏洞，版本下载链接：http://ftp.gnu.org/gnu/libtasn1/libtasn1-4.19.0.tar.gz<p>
  EffectLocalImage:
  
      ImageID: sha256:f7003b0ea5da02142c5a1e428ba14414203e322d635134ac3bbb13c63884e8a8   
      ImageName: op-prod.tencentcloudcr.com/op/op-wxapi:latest
  
  EffectRepoImage:
  
  EffectContainer:
  
</details>

<details><summary><b>
  CVE-2024-23334</b></summary>
  Name: aiohttp 路径遍历漏洞 (CVE-2024-23334)<p>
  CategoryType: WEB<p>
  Level: <p>
  SubmitTime: 2024-02-27 23:54:47
  Describe: aiohttp是一个用于异步网络编程的Python库，支持客户端和服务器端的网络通信。在aiohttp构建的Web服务中存在路径遍历漏洞，漏洞源于配置aiohttp中的静态资源解析，使用了不安全的参数follow_symlinks，代码如routes.static("/static", static_dir, follow_symlinks=True)成功利用该漏洞可读取服务器上任意文件。<p>
  DefenseSolution: 目前已有更新版本修复该漏洞，建议受漏洞影响的用户升级组件到最新版本。参考链接：https://github.com/aio-libs/aiohttp/releases/tag/v3.9.2<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-23342</b></summary>
  Name: ecdsa 安全漏洞(CVE-2024-23342)<p>
  CategoryType: WEB<p>
  Level: <p>
  SubmitTime: 2024-01-23 16:15:00
  Describe: python-ecdsa是一款基于Python的签名验证插件。 ecdsa 0.18.0及之前版本存在安全漏洞，该漏洞源于容易受到Minerva攻击。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-49766</b></summary>
  Name: Werkzeug 路径遍历漏洞(CVE-2024-49766)<p>
  CategoryType: WEB<p>
  Level: <p>
  SubmitTime: 2024-10-26 12:15:00
  Describe: Werkzeug是Pallets开源的一个全面的 WSGI web 应用程序库。 Werkzeug 3.0.6之前版本存在路径遍历漏洞，该漏洞源于在Windows系统上且Python版本小于3.11时，os.path.isabs无法捕捉到UNC路径，导致Werkzeug的safe_join函数可能生成不安全的路径，从而潜在地允许非预期的数据访问。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2024-22190</b></summary>
  Name: GitPython 代码问题漏洞(CVE-2024-22190)<p>
  CategoryType: WEB<p>
  Level: <p>
  SubmitTime: 2024-01-11 18:15:00
  Describe: GitPython是gitpython-developers开源的一个用于与 Git 存储库交互的 Python 库。 GitPython 3.1.40及之前版本存在代码问题漏洞，该漏洞源于允许攻击者通过不受信任的搜索路径执行任意代码。<p>
  DefenseSolution: 建议关注厂商公告或升级到最新版本。<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-47248</b></summary>
  Name: Apache Arrow PyArrow 任意代码执行漏洞(CVE-2023-47248)(CVE-2023-47248)<p>
  CategoryType: WEB<p>
  Level: <p>
  SubmitTime: 2023-11-09 09:15:00
  Describe: Apache Arrow是美国阿帕奇（Apache）基金会的一款用于内存数据处理的跨语言开发平台。该平台支持C、C++、C＃、Go和Java等编程语言，并提供进程间通信等功能。 Apache Arrow 0.14.0版本至14.0.0版本存在安全漏洞，该漏洞源于存在不受信任的数据反序列化，允许攻击者执行任意代码。<p>
  DefenseSolution: 1、升级方案目前官方已针对该漏洞发布新版本，请受影响的用户尽快升级版本进行防护，下载链接：https://github.com/apache/arrow/tags2、其他防护措施若相关用户暂时无法进行升级操作，可根据官方提供的单独“pyarrow-hotfix”软件包来禁用旧版本PyArrow上的漏洞。详细内容请参考：https://pypi.org/project/pyarrow-hotfix/<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2023-44487</b></summary>
  Name: Apache HTTP/2 协议拒绝服务漏洞(CVE-2023-44487)<p>
  CategoryType: WEB<p>
  Level: <p>
  SubmitTime: 2023-10-09 14:15:00
  Describe: HTTP/2 网络协议是HTTP(超文本传输协议)的第二个版本，通过客户端和服务器之间的多路复用(即：同时在单个连接上发送多个HTTP请求和响应)提高数据传输的性能和效率，互联网中约 62% 的服务使用 HTTP/2 协议。HTTP/2 协议的 Rapid Reset 缺陷指攻击者可以在 HTTP/2 协议中创建新的多路复用流，然后立即发送取消流(RST_STREAM)，导致服务器不断分配资源处理流的创建和取消请求，最终资源耗尽导致拒绝服务。目前此漏洞已被在野利用，并且影响产品较多，目前 Netty、Go、Apache tomcat、grpc-go、jetty、nghttp2、Apache traffic server、Nginx、Vespa Cloud等修复该漏洞。Nginx 默认配置允许客户端最多保持1000个HTTP连接(可通过 keepalive 配置)，默认配置下不受该漏洞影响。<p>
  DefenseSolution: 一、建议受影响用户升级至以下版本:(1) Netty >= 4.1.100.Final：参考链接：https://github.com/netty/netty/releases/tag/netty-4.1.100.Final(2) Go >= 1.21.3、1.20.10：参考链接：https://github.com/golang/go/tags(3) Apache Tomcat >= 11.0.0-M12、10.1.14、9.0.81、8.5.94：参考链接：https://tomcat.apache.org/security-11.htmlFixed_in_Apache_Tomcat_11.0.0-M12参考链接：https://tomcat.apache.org/security-10.htmlFixed_in_Apache_Tomcat_10.1.14参考链接：https://tomcat.apache.org/security-9.htmlFixed_in_Apache_Tomcat_9.0.81参考链接：https://tomcat.apache.org/security-8.htmlFixed_in_Apache_Tomcat_8.5.94(4) grpc-go >= 1.58.3、1.57.1、1.56.3：参考链接：https://github.com/grpc/grpc-go/releases(5) jetty >= 12.0.2、10.0.17、11.0.17、9.4.53.v20231009：参考链接：https://github.com/eclipse/jetty.project/releases(6) nghttp2 >= v1.57.0：参考链接：https://github.com/nghttp2/nghttp2/releases(7) Apache Traffic Server >= 8.1.9、9.2.3：参考链接：https://github.com/apache/trafficserver/tags二、缓解方案(1) 启用waf或ddos防御相关安全系统（此类系统一般会有速率限制，可间接缓解该漏洞）；(2) 避免将应用完全暴露至公网；(3) 在Web服务上禁用HTTP2协议<p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>

<details><summary><b>
  CVE-2021-32292</b></summary>
  Name: json-c 缓冲区错误漏洞<p>
  CategoryType: WEB<p>
  Level: <p>
  SubmitTime: 2023-08-23 11:16:00
  Describe: json-c是一款基于C语言的JSON解析器。 json-c 0.15-20200726及之前版本存在缓冲区错误漏洞，该漏洞源于函数parseit存在缓冲区溢出漏洞。攻击者可利用该漏洞执行任意代码。<p>
  DefenseSolution: <p>
  EffectLocalImage:
  
  EffectRepoImage:
  
  EffectContainer:
  
      ContainerID: b662f3574222e33c997597a9514f8c41267cafa5fa82185512ca2c55503e710c    
      ContainerName: /k8s_airflow-triggerer_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
      ContainerID: c146e2dbde06561485dafde400bff86306b5709921a341a2fcf6429be305c225    
      ContainerName: /k8s_check-db_openmetadata-dependencies-triggerer-54bc7656b9-ghqsn_informatica_6f5422ad-eaae-4f83-ab26-3235f118fc09_0
  
</details>



#### Web Vulnerability Risk

  <p>No items found.<p>
