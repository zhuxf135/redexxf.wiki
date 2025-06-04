
__Scan Execution date:__   
__Scan Id:__   
__Scan Status:__ 

#### Vulnerability Risk

  <p>No items found.<p>


#### Emergency Vulnerability Risk


<details><summary><b>
  CVE-2024-45216</b></summary>
  Name: Apache Solr 安全漏洞（CVE-2024-45216）<p>
  Lables: 
  VulType: 应用漏洞<p>
  Level: 高<p>
  Describe: Apache Solr是美国阿帕奇（Apache）基金会的一款基于Lucene（一款全文搜索引擎）的搜索服务器。该产品支持层面搜索、垂直搜索、高亮显示搜索结果等。 Apache Solr 5.3.0至8.11.4之前版本和9.0.0至9.7.0之前版本存在安全漏洞，该漏洞源于存在身份验证不当漏洞，从而可使用虚假URL路径结尾绕过身份验证。<p>
  DefenseSolution: 1.官方已发布漏洞补丁及修复版本，请评估业务是否受影响后，酌情升级至安全版本。
【备注】：建议您在升级前做好数据备份工作，避免出现意外。
https://solr.apache.org/downloads.html
2.临时缓解方案：
- 若非必要，避免将Solr实例暴露在公共互联网上。
- 通过拦截URL中带有 “:/admin/info/key” 特征的恶意请求。<p>
  EffectHost:

      HostName: xsnl62w528s    HostIP: 10.31.149.97  InstanceId: ins-84s7zklf
      
      HostName: xsnl62w529x    HostIP: 10.31.149.85  InstanceId: ins-84jcckrz

</details>

<details><summary><b>
  CVE-2021-39141</b></summary>
  Name: XStream 代码问题漏洞（CVE-2021-39141）<p>
  Lables: 
  VulType: 应用漏洞<p>
  Level: 高<p>
  Describe: XStream是XStream（Xstream）团队的一个轻量级的、简单易用的开源Java类库，它主要用于将对象序列化成XML（JSON）或反序列化为对象。 
XStream 1.4.17及之前版本存在代码问题漏洞，远程攻击者可以通过操纵处理后的输入流，从远程主机加载和执行任意代码。<p>
  DefenseSolution: 目前厂商已发布升级补丁以修复漏洞，建议受影响的用户，及时升级至1.4.18及以上版本。
补丁获取链接：https://x-stream.github.io/download.html<p>
  EffectHost:

      HostName: xsnl62w528s    HostIP: 10.31.149.97  InstanceId: ins-84s7zklf

</details>

<details><summary><b>
  CVE-2021-39144</b></summary>
  Name: XStream < 1.4.18 任意代码执行漏洞（CVE-2021-39144）<p>
  Lables: 
  VulType: 应用漏洞<p>
  Level: 高<p>
  Describe: XStream是XStream（Xstream）团队的一个轻量级的、简单易用的开源Java类库，它主要用于将对象序列化成XML（JSON）或反序列化为对象。
XStream 1.4.17及之前版本存在代码问题漏洞，远程攻击者可以通过操纵处理后的输入流，从远程主机加载和执行任意代码。<p>
  DefenseSolution: 目前厂商已发布升级补丁以修复漏洞，建议受影响的用户，及时升级至1.4.18及以上版本。
补丁获取链接：https://x-stream.github.io/download.html<p>
  EffectHost:

      HostName: xsnl62w528s    HostIP: 10.31.149.97  InstanceId: ins-84s7zklf

</details>

<details><summary><b>
  CVE-2020-36179</b></summary>
  Name: Jackson-databind 反序列化漏洞 (CVE-2020-36179)<p>
  Lables: 
  VulType: 应用漏洞<p>
  Level: 高<p>
  Describe: 2021年1月7日，jackson-databind官方发布安全通告，披露jackson-databind < 2.9.10.8存在多个反序列化远程代码执行漏洞（CVE-2020-36179 ~ CVE-2020-36189），利用该漏洞，攻击者可远程执行代码，控制服务器。<p>
  DefenseSolution: 建议受影响的用户，及时升级至2.9.10.8及以上版本。
参考链接：https://github.com/FasterXML/jackson-databind/tags<p>
  EffectHost:

      HostName: xsnl62w528s    HostIP: 10.31.149.97  InstanceId: ins-84s7zklf
      
      HostName: xsnl62w529x    HostIP: 10.31.149.85  InstanceId: ins-84jcckrz

</details>

<details><summary><b>
  CVE-2020-36184</b></summary>
  Name: FasterXML jackson-databind 代码问题漏洞（CVE-2020-36184）<p>
  Lables: 
  VulType: 应用漏洞<p>
  Level: 高<p>
  Describe: FasterXML jackson-databind是一个基于JAVA可以将XML和JSON等数据格式与JAVA对象进行转换的库。Jackson可以轻松的将Java对象转换成json对象和xml文档，同样也可以将json、xml转换成Java对象。 
FasterXML jackson-databind 2.x before 2.9.10.8 存在代码问题漏洞，该漏洞源于org.apache.tomcat.dbcp.dbcp2.datasources.PerUserPoolDataSource错误地处理serialization gadgets 和 typing的交互。<p>
  DefenseSolution: 目前厂商已发布升级补丁以修复漏洞，建议受影响的用户，及时升级至2.9.10.8及以上版本。
补丁获取链接：https://github.com/FasterXML/jackson-databind/tags<p>
  EffectHost:

      HostName: xsnl62w528s    HostIP: 10.31.149.97  InstanceId: ins-84s7zklf
      
      HostName: xsnl62w529x    HostIP: 10.31.149.85  InstanceId: ins-84jcckrz

</details>

<details><summary><b>
  CVE-2020-36188</b></summary>
  Name: FasterXML jackson-databind 代码问题漏洞（CVE-2020-36188）<p>
  Lables: 
  VulType: 应用漏洞<p>
  Level: 高<p>
  Describe: FasterXML jackson-databind是一个基于JAVA可以将XML和JSON等数据格式与JAVA对象进行转换的库。Jackson可以轻松的将Java对象转换成json对象和xml文档，同样也可以将json、xml转换成Java对象。 
FasterXML jackson-databind 2.x before 2.9.10.8 存在代码问题漏洞，该漏洞源于com.newrelic.agent.deps.ch.qos.logback.core.db.JNDIConnectionSource错误地处理serialization gadgets 和 typing的交互。<p>
  DefenseSolution: 目前厂商已发布升级补丁以修复漏洞，建议受影响的用户，及时升级至2.9.10.8及以上版本。
补丁获取链接：https://github.com/FasterXML/jackson-databind/tags<p>
  EffectHost:

      HostName: xsnl62w528s    HostIP: 10.31.149.97  InstanceId: ins-84s7zklf
      
      HostName: xsnl62w529x    HostIP: 10.31.149.85  InstanceId: ins-84jcckrz

</details>

<details><summary><b>
  CVE-2019-14439</b></summary>
  Name: FasterXML jackson-databind 信息泄露漏洞（CVE-2019-14439）<p>
  Lables: 
  VulType: 应用漏洞<p>
  Level: 高<p>
  Describe: FasterXML Jackson是美国FasterXML公司的一款适用于Java的数据处理工具。jackson-databind是其中的一个具有数据绑定功能的组件。 
FasterXML jackson-databind 2.9.9.2之前的2.x版本中存在安全漏洞。目前尚无此漏洞的相关信息，请随时关注CNNVD或厂商公告。<p>
  DefenseSolution: 1. 升级到以下安全版本：
 jackson-databind >= 2.9.9.2
 jackson-databind >= 2.10.0
 jackson-databind >= 2.7.9.6
 jackson-databind >= 2.8.11.4		
2. 目前厂商已发布升级补丁以修复漏洞，补丁获取链接：https://github.com/FasterXML/jackson-databind/tags<p>
  EffectHost:

      HostName: xsnl62w528s    HostIP: 10.31.149.97  InstanceId: ins-84s7zklf
      
      HostName: xsnl62w529x    HostIP: 10.31.149.85  InstanceId: ins-84jcckrz

</details>

