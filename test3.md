# Jinja2 生成的 Markdown

**作者**: Python


<details><summary><b>
  CVE-2020-10029</b></summary><p>
  Name: GNU C Library 缓冲区错误漏洞 (CVE-2020-10029)<p>
  CVSSV3Score: 5.5<p>
  Describe: GNUCLibrary（glibc，libc6）是一种按照LGPL许可协议发布的开源免费的C语言编译程序。GNUCLibrary2.32之前版本中存在缓冲区错误漏洞。该漏洞源于网络系统或产品在内存上执行操作时，未正确验证数据边界，导致向关联的其他内存位置上执行了错误的读写操作。攻击者可利用该漏洞导致缓冲区溢出或堆溢出等。<p>
  Reference: <blockquote>["http://lists.opensuse.org/opensuse-security-announce/2020-03/msg00033.html", "https://lists.fedoraproject.org/archives/list/package-announce@lists.fedoraproject.org/message/23N76M3EDP2GIW4GOIQRYTKRE7PPBRB2/", "https://lists.fedoraproject.org/archives/list/package-announce@lists.fedoraproject.org/message/JZTFUD5VH2GU3YOXA2KBQSBIDZRDWNZ3/", "https://lists.fedoraproject.org/archives/list/package-announce@lists.fedoraproject.org/message/VU5JJGENOK7K4X5RYAA5PL647C6HD22E/", "https://security.gentoo.org/glsa/202006-04", "https://security.netapp.com/advisory/ntap-20200327-0003/", "https://sourceware.org/bugzilla/show_bug.cgi?id=25487", "https://sourceware.org/git/gitweb.cgi?p=glibc.git;a=commit;h=9333498794cde1d5cca518badf79533a24114b6f", "https://usn.ubuntu.com/4416-1/"]
  </blockquote>
  </details>


<details><summary><b>
  CVE-2020-24977</b></summary><p>
  Name: libxml2 缓冲区溢出漏洞 (CVE-2020-24977)<p>
  CVSSV3Score: 6.5<p>
  Describe: libxml2是一款使用C语言编写的用于解析XML文档的函数库。GNOMElibxml2v2.9.10和更早版本的libxml2/entities.c的xmlEncodeEntitiesInternal中存在缓冲区溢出漏洞，该漏洞源于网络系统或产品在内存上执行操作时，未正确验证数据边界，导致向关联的其他内存位置上执行了错误的读写操作。攻击者可利用该漏洞导致缓冲区溢出或堆溢出等。<p>
  Reference: <blockquote>["http://lists.opensuse.org/opensuse-security-announce/2020-09/msg00036.html", "http://lists.opensuse.org/opensuse-security-announce/2020-09/msg00061.html", "https://gitlab.gnome.org/GNOME/libxml2/-/commit/50f06b3efb638efb0abd95dc62dca05ae67882c2", "https://gitlab.gnome.org/GNOME/libxml2/-/issues/178", "https://lists.debian.org/debian-lts-announce/2020/09/msg00009.html", "https://lists.fedoraproject.org/archives/list/package-announce@lists.fedoraproject.org/message/2NQ5GTDYOVH26PBCPYXXMGW5ZZXWMGZC/", "https://lists.fedoraproject.org/archives/list/package-announce@lists.fedoraproject.org/message/5KTUAGDLEHTH6HU66HBFAFTSQ3OKRAN3/", "https://lists.fedoraproject.org/archives/list/package-announce@lists.fedoraproject.org/message/674LQPJO2P2XTBTREFR5LOZMBTZ4PZAY/", "https://lists.fedoraproject.org/archives/list/package-announce@lists.fedoraproject.org/message/7KQXOHIE3MNY3VQXEN7LDQUJNIHOVHAW/"]
  </blockquote>
  </details>


<details><summary><b>
  CVE-2021-3537</b></summary><p>
  Name: libxml2 安全漏洞 (CVE-2021-3537)<p>
  CVSSV3Score: 5.9<p>
  Describe: libxml2是开源的一个用来解析XML文档的函数库。它用C语言写成，并且能为多种语言所调用，例如C语言，C++，XSH。libxml2存在安全漏洞，攻击者可利用该漏洞使应用程序崩溃。<p>
  Reference: <blockquote>["https://bugzilla.redhat.com/show_bug.cgi?id=1956522", "https://lists.fedoraproject.org/archives/list/package-announce@lists.fedoraproject.org/message/QVM4UJ3376I6ZVOYMHBNX4GY3NIV52WV/", "https://lists.debian.org/debian-lts-announce/2021/05/msg00008.html", "https://lists.fedoraproject.org/archives/list/package-announce@lists.fedoraproject.org/message/BZOMV5J4PMZAORVT64BKLV6YIZAFDGX6/", "https://security.netapp.com/advisory/ntap-20210625-0002/", "https://security.gentoo.org/glsa/202107-05", "https://www.oracle.com/security-alerts/cpuoct2021.html"]
  </blockquote>
  </details>


<details><summary><b>
  CVE-2021-3541</b></summary><p>
  Name: libxml2 安全漏洞 (CVE-2021-3541)<p>
  CVSSV3Score: 6.5<p>
  Describe: libxml2是开源的一个用来解析XML文档的函数库。它用C语言写成，并且能为多种语言所调用，例如C语言，C++，XSH。libxml2存在安全漏洞。攻击者可利用该漏洞触发拒绝服务攻击。<p>
  Reference: <blockquote>["https://bugzilla.redhat.com/show_bug.cgi?id=1950515", "https://security.netapp.com/advisory/ntap-20210805-0007/"]
  </blockquote>
  </details>


<details><summary><b>
  CVE-2021-33910</b></summary><p>
  Name: systemd 安全漏洞 (CVE-2021-33910)<p>
  CVSSV3Score: 5.5<p>
  Describe: systemd是德国LennartPoettering个人开发者的一款基于Linux的系统和服务管理器。该产品兼容了SysV和LSB的启动脚本，且提供了一个用来表示系统服务间依赖关系的框架。systemd220到248版本存在安全漏洞，该漏洞源于basic/unit-name.c的内存分配具有过大的大小值。本地攻击者可利用该漏洞将文件系统挂载在很长的路径上，通过在堆栈中分配很大的空间使systemd和整个系统崩溃。<p>
  Reference: <blockquote>["https://github.com/systemd/systemd/pull/20256/commits/441e0115646d54f080e5c3bb0ba477c892861ab9", "https://www.openwall.com/lists/oss-security/2021/07/20/2", "https://security.gentoo.org/glsa/202107-48", "https://www.debian.org/security/2021/dsa-4942", "http://packetstormsecurity.com/files/163621/Sequoia-A-Deep-Root-In-Linuxs-Filesystem-Layer.html", "https://github.com/systemd/systemd-stable/commit/764b74113e36ac5219a4b82a05f311b5a92136ce", "https://github.com/systemd/systemd-stable/commit/4a1c5f34bd3e1daed4490e9d97918e504d19733b", "https://lists.fedoraproject.org/archives/list/package-announce@lists.fedoraproject.org/message/2LSDMHAKI4LGFOCSPXNVVSEWQFAVFWR7/", "https://github.com/systemd/systemd-stable/commit/b00674347337b7531c92fdb65590ab253bb57538", "https://github.com/systemd/systemd/commit/b34a4f0e6729de292cb3b0c03c1d48f246ad896b", "https://github.com/systemd/systemd-stable/commit/cfd14c65374027b34dbbc4f0551456c5dc2d1f61"]
  </blockquote>
  </details>


<details><summary><b>
  CVE-2021-37600</b></summary><p>
  Name: util-linux 输入验证错误漏洞(CVE-2021-37600)<p>
  CVSSV3Score: 5.5<p>
  Describe: util-linux是开源的一个软件包。 
util-linux 2.37.1版本存在输入验证错误漏洞，该漏洞源于util-linux存在整数溢出。攻击者可利用该漏洞导致/proc/sysvipc/sem文件中有大量资源的方式使用系统资源，从而导致缓冲区溢出。<p>
  Reference: <blockquote>["https://github.com/karelzak/util-linux/commit/1c9143d0c1f979c3daf10e1c37b5b1e916c22a1c", "https://github.com/karelzak/util-linux/issues/1395", "https://security.netapp.com/advisory/ntap-20210902-0002/"]
  </blockquote>
  </details>


<details><summary><b>
  CVE-2021-37750</b></summary><p>
  Name: MIT Kerberos 安全漏洞 (CVE-2021-37750)<p>
  CVSSV3Score: 6.5<p>
  Describe: MITKerberos是美国麻省理工（MIT）的一个用于在网络集群中进行身份验证的软件。Kerberos同时作为一种网络认证协议，其设计目标是通过密钥系统为客户机/服务器应用程序提供强大的认证服务。MITKerberos5存在安全漏洞，该漏洞源于软件中的密钥分发中心在kdc/do_tgs_req.c文件中缺少服务器字段的快速内部主体，导致了空指针解引用。<p>
  Reference: <blockquote>["https://github.com/krb5/krb5/releases", "https://web.mit.edu/kerberos/advisories/", "https://github.com/krb5/krb5/commit/d775c95af7606a51bf79547a94fa52ddd1cb7f49", "https://lists.fedoraproject.org/archives/list/package-announce@lists.fedoraproject.org/message/MFCLW7D46E4VCREKKH453T5DA4XOLHU2/", "https://security.netapp.com/advisory/ntap-20210923-0002/", "https://lists.debian.org/debian-lts-announce/2021/09/msg00019.html"]
  </blockquote>
  </details>


<details><summary><b>
  CVE-2021-40528</b></summary><p>
  Name: Libgcrypt 加密问题漏洞(CVE-2021-40528)<p>
  CVSSV3Score: 5.9<p>
  Describe: Libgcrypt是GNU计划开发（Gnu计划开发）的一个基于GnuPG代码的通用加密库。该库实现了各种加密算法，包括对称密码、哈希算法、公开密钥算法等。 Libgcrypt 1.9.4之前版本存在加密问题漏洞，该漏洞源于在1.9.4之前的Libgcrypt中的ElGamal实现允许明文恢复，因为在两个密码库之间的交互过程中，接收方公钥定义的质数、接收方公钥定义的生成器、和发送方的临时指数可能导致对OpenPGP的交叉配置攻击。<p>
  Reference: <blockquote>["https://ibm.github.io/system-security-research-updates/2021/07/20/insecurity-elgamal-pt1", "https://ibm.github.io/system-security-research-updates/2021/09/06/insecurity-elgamal-pt2", "https://eprint.iacr.org/2021/923", "https://git.gnupg.org/cgi-bin/gitweb.cgi?p=libgcrypt.git;a=commit;h=3462280f2e23e16adf3ed5176e0f2413d8861320", "https://security.gentoo.org/glsa/202210-13"]
  </blockquote>
  </details>


<details><summary><b>
  CVE-2021-22947</b></summary><p>
  Name: Migration Toolkit For Containers 数据伪造问题漏洞(CVE-2021-22947)<p>
  CVSSV3Score: 5.9<p>
  Describe: Red Hat Migration Toolkit For Containers（Mtc）是美国红帽（Red Hat）公司的一个容器迁移工具包。用于提供基于 Kubernetes 自定义资源的 Web 控制台和 Api，以帮助控制迁移并最大程度地减少应用程序停机时间。 Migration Toolkit For Containers 存在数据伪造问题漏洞。该漏洞源于不正确的命名空间处理可能导致未授权。<p>
  Reference: <blockquote>["https://hackerone.com/reports/1334763", "https://lists.debian.org/debian-lts-announce/2021/09/msg00022.html", "https://lists.fedoraproject.org/archives/list/package-announce@lists.fedoraproject.org/message/RWLEC6YVEM2HWUBX67SDGPSY4CQB72OE/", "https://www.oracle.com/security-alerts/cpuoct2021.html", "https://security.netapp.com/advisory/ntap-20211029-0003/", "https://lists.fedoraproject.org/archives/list/package-announce@lists.fedoraproject.org/message/APOAK4X73EJTAPTSVT7IRVDMUWVXNWGD/", "https://www.oracle.com/security-alerts/cpujan2022.html", "https://cert-portal.siemens.com/productcert/pdf/ssa-389290.pdf", "https://support.apple.com/kb/HT213183", "http://seclists.org/fulldisclosure/2022/Mar/29", "https://www.oracle.com/security-alerts/cpuapr2022.html", "https://www.oracle.com/security-alerts/cpujul2022.html", "https://www.debian.org/security/2022/dsa-5197", "https://lists.debian.org/debian-lts-announce/2022/08/msg00017.html", "https://security.gentoo.org/glsa/202212-01"]
  </blockquote>
  </details>


<details><summary><b>
  CVE-2020-21913</b></summary><p>
  Name: IBM International Components for Unicode 资源管理错误漏洞(CVE-2020-21913)<p>
  CVSSV3Score: 5.5<p>
  Describe: IBM International Components for Unicode（ICU）是美国IBM公司的一个为C/C++和Java编程语言提供了一整套操作Unicode数据的函数库，也是一个用于支持软件国际化的开源项目。 
Unicode的国际组件(ICU-20850)存在安全漏洞，该漏洞源于在文件工具pkgdata pkgdata.cpp的pkg createWithAssemblyCode函数中包含一个使用后免费错误。<p>
  Reference: <blockquote>["https://github.com/unicode-org/icu/pull/886", "https://unicode-org.atlassian.net/browse/ICU-20850", "https://lists.debian.org/debian-lts-announce/2021/10/msg00008.html", "https://www.debian.org/security/2021/dsa-5014"]
  </blockquote>
  </details>

