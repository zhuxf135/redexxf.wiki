# Jinja2 生成的 Markdown

**作者**: Python


<details><summary><b>
  CVE-2020-10029</b></summary><blockquote><p>
  Name: GNU C Library 缓冲区错误漏洞 (CVE-2020-10029)<p>
  CVSSV3Score: 5.5<p>
  Describe: GNUCLibrary（glibc，libc6）是一种按照LGPL许可协议发布的开源免费的C语言编译程序。GNUCLibrary2.32之前版本中存在缓冲区错误漏洞。该漏洞源于网络系统或产品在内存上执行操作时，未正确验证数据边界，导致向关联的其他内存位置上执行了错误的读写操作。攻击者可利用该漏洞导致缓冲区溢出或堆溢出等。
  </details>


<details><summary><b>
  CVE-2020-24977</b></summary><blockquote><p>
  Name: libxml2 缓冲区溢出漏洞 (CVE-2020-24977)<p>
  CVSSV3Score: 6.5<p>
  Describe: libxml2是一款使用C语言编写的用于解析XML文档的函数库。GNOMElibxml2v2.9.10和更早版本的libxml2/entities.c的xmlEncodeEntitiesInternal中存在缓冲区溢出漏洞，该漏洞源于网络系统或产品在内存上执行操作时，未正确验证数据边界，导致向关联的其他内存位置上执行了错误的读写操作。攻击者可利用该漏洞导致缓冲区溢出或堆溢出等。
  </details>


<details><summary><b>
  CVE-2021-3537</b></summary><blockquote><p>
  Name: libxml2 安全漏洞 (CVE-2021-3537)<p>
  CVSSV3Score: 5.9<p>
  Describe: libxml2是开源的一个用来解析XML文档的函数库。它用C语言写成，并且能为多种语言所调用，例如C语言，C++，XSH。libxml2存在安全漏洞，攻击者可利用该漏洞使应用程序崩溃。
  </details>


<details><summary><b>
  CVE-2021-3541</b></summary><blockquote><p>
  Name: libxml2 安全漏洞 (CVE-2021-3541)<p>
  CVSSV3Score: 6.5<p>
  Describe: libxml2是开源的一个用来解析XML文档的函数库。它用C语言写成，并且能为多种语言所调用，例如C语言，C++，XSH。libxml2存在安全漏洞。攻击者可利用该漏洞触发拒绝服务攻击。
  </details>


<details><summary><b>
  CVE-2021-33910</b></summary><blockquote><p>
  Name: systemd 安全漏洞 (CVE-2021-33910)<p>
  CVSSV3Score: 5.5<p>
  Describe: systemd是德国LennartPoettering个人开发者的一款基于Linux的系统和服务管理器。该产品兼容了SysV和LSB的启动脚本，且提供了一个用来表示系统服务间依赖关系的框架。systemd220到248版本存在安全漏洞，该漏洞源于basic/unit-name.c的内存分配具有过大的大小值。本地攻击者可利用该漏洞将文件系统挂载在很长的路径上，通过在堆栈中分配很大的空间使systemd和整个系统崩溃。
  </details>


<details><summary><b>
  CVE-2021-37600</b></summary><blockquote><p>
  Name: util-linux 输入验证错误漏洞(CVE-2021-37600)<p>
  CVSSV3Score: 5.5<p>
  Describe: util-linux是开源的一个软件包。 
util-linux 2.37.1版本存在输入验证错误漏洞，该漏洞源于util-linux存在整数溢出。攻击者可利用该漏洞导致/proc/sysvipc/sem文件中有大量资源的方式使用系统资源，从而导致缓冲区溢出。
  </details>


<details><summary><b>
  CVE-2021-37750</b></summary><blockquote><p>
  Name: MIT Kerberos 安全漏洞 (CVE-2021-37750)<p>
  CVSSV3Score: 6.5<p>
  Describe: MITKerberos是美国麻省理工（MIT）的一个用于在网络集群中进行身份验证的软件。Kerberos同时作为一种网络认证协议，其设计目标是通过密钥系统为客户机/服务器应用程序提供强大的认证服务。MITKerberos5存在安全漏洞，该漏洞源于软件中的密钥分发中心在kdc/do_tgs_req.c文件中缺少服务器字段的快速内部主体，导致了空指针解引用。
  </details>


<details><summary><b>
  CVE-2021-40528</b></summary><blockquote><p>
  Name: Libgcrypt 加密问题漏洞(CVE-2021-40528)<p>
  CVSSV3Score: 5.9<p>
  Describe: Libgcrypt是GNU计划开发（Gnu计划开发）的一个基于GnuPG代码的通用加密库。该库实现了各种加密算法，包括对称密码、哈希算法、公开密钥算法等。 Libgcrypt 1.9.4之前版本存在加密问题漏洞，该漏洞源于在1.9.4之前的Libgcrypt中的ElGamal实现允许明文恢复，因为在两个密码库之间的交互过程中，接收方公钥定义的质数、接收方公钥定义的生成器、和发送方的临时指数可能导致对OpenPGP的交叉配置攻击。
  </details>


<details><summary><b>
  CVE-2021-22947</b></summary><blockquote><p>
  Name: Migration Toolkit For Containers 数据伪造问题漏洞(CVE-2021-22947)<p>
  CVSSV3Score: 5.9<p>
  Describe: Red Hat Migration Toolkit For Containers（Mtc）是美国红帽（Red Hat）公司的一个容器迁移工具包。用于提供基于 Kubernetes 自定义资源的 Web 控制台和 Api，以帮助控制迁移并最大程度地减少应用程序停机时间。 Migration Toolkit For Containers 存在数据伪造问题漏洞。该漏洞源于不正确的命名空间处理可能导致未授权。
  </details>


<details><summary><b>
  CVE-2020-21913</b></summary><blockquote><p>
  Name: IBM International Components for Unicode 资源管理错误漏洞(CVE-2020-21913)<p>
  CVSSV3Score: 5.5<p>
  Describe: IBM International Components for Unicode（ICU）是美国IBM公司的一个为C/C++和Java编程语言提供了一整套操作Unicode数据的函数库，也是一个用于支持软件国际化的开源项目。 
Unicode的国际组件(ICU-20850)存在安全漏洞，该漏洞源于在文件工具pkgdata pkgdata.cpp的pkg createWithAssemblyCode函数中包含一个使用后免费错误。
  </details>

