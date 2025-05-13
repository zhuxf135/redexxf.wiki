
__ImageName:__ nginx  
__ImageID:__ sha256:3ee670cefff50fc133175fd1e402a32d8fb829eca895291a34868da9f0d20423  
__Scan Execution date:__ 2025-05-08 11:57:16  
__Scan Id:__ 12344324  
__Scan Status:__ complete

## Vulnerability Summary
<table align="center" >
  <tr align="center">    
    <th>🔴 High</th>
    <th>🟠 Medium</th>
    <th>🟢 Low</th>
  </tr>
  <tr align="center">
    <td> 22 </td>
    <td> 0 </td>
    <td> 0 </td>
  </tr>
</table>

##  🔴 High Risk
#### 漏洞风险


<details><summary><b>
  CVE-2019-5482</b></summary>
  Name: Haxx libcurl 缓冲区错误漏洞 (CVE-2019-5482)<p>
  CvssScore: 6.3<p>
  Describe: Haxxlibcurl是瑞典Haxx公司的一款开源的客户端URL传输库。该产品支持FTP、SFTP、TFTP和HTTP等协议。Haxxlibcurl7.19.4至7.65.3版本中存在缓冲区错误漏洞。该漏洞源于网络系统或产品在内存上执行操作时，未正确验证数据边界，导致向关联的其他内存位置上执行了错误的读写操作。攻击者可利用该漏洞导致缓冲区溢出或堆溢出等。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。
</details>

<details><summary><b>
  CVE-2021-3177</b></summary>
  Name: Python 缓冲区错误漏洞 (CVE-2021-3177)<p>
  CvssScore: 5.9<p>
  Describe: Python是Python基金会的一套开源的、面向对象的程序设计语言。该语言具有可扩展、支持模块和包、支持多种平台等特点。Python3.xthrough3.9.1存在缓冲区错误漏洞，该漏洞源于PyCArg_reprin_ctypes/callproc.c，攻击者可利用该漏洞执行远程代码。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。
</details>

<details><summary><b>
  CVE-2021-43527</b></summary>
  Name: Mozilla Network Security Services 缓冲区错误漏洞（CVE-2021-43527）<p>
  CvssScore: 9.8<p>
  Describe: Mozilla Network Security Services（NSS）是美国Mozilla基金会的一个函数库（网络安全服务库）。该产品可跨平台提供SSL、S/MIME和其他Internet安全标准支持。 
Mozilla Network Security Services（NSS）中的 verifies certificates 存在缓冲区错误漏洞，该漏洞源于在NSS验证证书的方式中存在缺陷。攻击者可通过使用NSS编译的客户端应用程序发起SSL TLS连接来触发漏洞。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。
</details>

<details><summary><b>
  CVE-2022-22822</b></summary>
  Name: Expat 代码执行漏洞（CVE-2022-22822）<p>
  CvssScore: 9.8<p>
  Describe: Expat是一款使用C语言编写的快速流式XML解析器。 
Expat（又名 libexpat）2.4.3 之前的版本中存在安全漏洞，该漏洞源于 xmlparse.c 中的 addBinding 存在整数溢出。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。
</details>

<details><summary><b>
  CVE-2022-22824</b></summary>
  Name: Expat 代码执行漏洞（CVE-2022-22824）<p>
  CvssScore: 9.8<p>
  Describe: Expat是一款使用C语言编写的快速流式XML解析器。 
Expat（又名 libexpat）2.4.3 之前的版本中存在安全漏洞，该漏洞源于 xmlparse.c 中的 defineAttribute 有整数溢出。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。
</details>

<details><summary><b>
  CVE-2022-22823</b></summary>
  Name: Expat 代码执行出漏洞（CVE-2022-22823）<p>
  CvssScore: 9.8<p>
  Describe: Expat是一款使用C语言编写的快速流式XML解析器。 
Expat（又名 libexpat）2.4.3 之前的版本中存在安全漏洞，该漏洞源于 xmlparse.c 中的 build_model 有整数溢出。<p>
  DefenseSolution: 建议您更新当前系统或软件至最新版，完成漏洞的修复。
</details>



#### 敏感信息


<details><summary><b>
  Dockerfile中环境变量包含密码</b></summary>
  DefenseSolution: 2024-05-06 10:49:58
/bin/sh -c #(nop)  ENV ROOTPASSWD=2473
  </details>

<details><summary><b>
  Dockerfile中环境变量包含密码</b></summary>
  DefenseSolution: 2024-05-06 10:50:10
/bin/sh -c #(nop)  ENV ROOTPASSWD=17666
  </details>

<details><summary><b>
  Dockerfile中环境变量包含密码</b></summary>
  DefenseSolution: 2024-05-06 10:50:08
/bin/sh -c #(nop)  ENV ROOTPASSWD=17065
  </details>

<details><summary><b>
  Dockerfile中环境变量包含密码</b></summary>
  DefenseSolution: 2024-05-06 10:50:05
/bin/sh -c #(nop)  ENV ROOTPASSWD=20419
  </details>

<details><summary><b>
  Dockerfile中环境变量包含密码</b></summary>
  DefenseSolution: 2024-05-06 10:50:03
/bin/sh -c #(nop)  ENV ROOTPASSWD=6079
  </details>

<details><summary><b>
  Dockerfile中环境变量包含密码</b></summary>
  DefenseSolution: 2024-05-06 10:50:00
/bin/sh -c #(nop)  ENV ROOTPASSWD=31991
  </details>

<details><summary><b>
  Dockerfile中环境变量包含密码</b></summary>
  DefenseSolution: 2024-05-06 10:49:53
/bin/sh -c #(nop)  ENV ROOTPASSWD=19826
  </details>

<details><summary><b>
  Dockerfile中环境变量包含密码</b></summary>
  DefenseSolution: 2024-05-06 10:49:49
/bin/sh -c #(nop)  ENV ROOTPASSWD=25831
  </details>

<details><summary><b>
  Dockerfile中环境变量包含密码</b></summary>
  DefenseSolution: 2024-05-06 10:49:51
/bin/sh -c #(nop)  ENV ROOTPASSWD=19978
  </details>

<details><summary><b>
  Dockerfile中环境变量包含密码</b></summary>
  DefenseSolution: 2024-05-06 10:50:12
/bin/sh -c #(nop)  ENV ROOTPASSWD=4883
  </details>



#### 木马病毒


<details><summary><b>
  stargate.lock</b></summary>
  Describe: 发现容器上存在恶意木马，您的容器可能已经失陷。
恶意木马通常会执行挖矿、文件删除、信息窃取和网络攻击等恶****<p>
  DefenseSolution: 1.检查恶意进程及非法端口，删除可疑的启动项和定时任务；
2.隔离或者删除相关的木马文件；
3.对系统进行风险排查，并进行安全加固，详情可参考如下链接： 
【Linux】https://cloud.tencent.com/document/product/296/9604 
【Windows】https://cloud.tencent.com/document/product/296/****
  </details>

<details><summary><b>
  stargate.lock</b></summary>
  Describe: Desc<p>
  DefenseSolution: Solution
  </details>

<details><summary><b>
  stargate.lock</b></summary>
  Describe: Desc<p>
  DefenseSolution: Solution
  </details>

<details><summary><b>
  stargate.lock</b></summary>
  Describe: 发现容器上存在恶意木马，您的容器可能已经失陷。
恶意木马通常会执行挖矿、文件删除、信息窃取和网络攻击等恶****<p>
  DefenseSolution: 1.检查恶意进程及非法端口，删除可疑的启动项和定时任务；
2.隔离或者删除相关的木马文件；
3.对系统进行风险排查，并进行安全加固，详情可参考如下链接： 
【Linux】https://cloud.tencent.com/document/product/296/9604 
【Windows】https://cloud.tencent.com/document/product/296/****
  </details>

<details><summary><b>
  stargate.lock</b></summary>
  Describe: Desc<p>
  DefenseSolution: Solution
  </details>

<details><summary><b>
  stargate.lock</b></summary>
  Describe: Desc<p>
  DefenseSolution: Solution
  </details>



##  🟠 Medium Risk 

  <p>No items found.<p>


##  🟢 Low Risk 

  <p>No items found.<p>
