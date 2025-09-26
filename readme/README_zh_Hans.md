[PRIVACY_template.md](..%2F..%2F..%2F..%2FDownloads%2FPRIVACY_template.md)## 中国药典检索工具

**作者：** feiwangoooh
**版本：** 0.0.1
**类型：** tool
**Github仓库：** https://github.com/feiwangoooh/chp_search_2020
**依赖项目：** https://ydz.chp.org.cn/#/main

### 工具介绍
- 《中华人民共和国药典》简称《中国药典》，依据《中华人民共和国药品管理法》组织制定和颁布实施。《中国药典》的英文名称为Pharmacopoeia of the People's Republic of China；英文简称为Chinese Pharmacopoeia；英文缩写为ChP。《中国药典》由一部、二部、三部、四部及其增补本组成。一部收载中药，二部收载化学药品，三部收载生物制品及相关通用技术要求，四部收载通用技术要求和药用辅料。 
- Chinese Pharmacopoeia(2020) Search Tool 是一个基于人工智能和向量数据库技术的中国药典检索工具。该工具利用爬虫技术获取中国药典2020版的全部内容，并通过向量化处理存储在Zilliz Cloud向量数据库中。用户可以通过自然语言查询的方式检索药典中的相关信息，包括中药、化学药品、生物制品和通用技术要求等内容。工具采用通义千问的文本嵌入模型和重排序技术，能够准确理解用户查询意图并返回最相关的药典条目。

### 工作原理

1. **数据获取**：通过网络爬虫技术抓取中国药典2020版的全部内容
2. **向量化处理**：使用文本嵌入模型将药典内容转换为向量表示
3. **存储检索**：将向量数据存储在Zilliz Cloud向量数据库中，支持高效的相似性搜索
4. **查询处理**：用户输入查询语句后，系统将其向量化并在数据库中检索相似条目
5. **结果排序**：使用重排序模型对检索结果进行相关性排序，返回最匹配的结果

### 主要特性

- 支持中药、化学药品、生物制品等多种药典内容检索
- 基于语义的智能搜索，不仅限于关键词匹配
- 集成重排序模型，提高检索结果的相关性
- 易于集成到Dify平台的AI应用中

### 使用场景

- 药学研究和教育
- 药品质量控制参考
- 医药行业从业人员查询工具
- 医疗健康相关的AI应用集成

### 配置与使用

#### 1. 申请API密钥

从阿里云百炼平台获取[API Key](https://bailian.console.aliyun.com/?tab=model#/api-key).

#### 2. 从插件市场获取中国药典(2020)检索工具

从dify插件市场找到中国药典检索工具并安装它。  

![img](../images/tool1.png)  


#### 3. 在Dify中填写配置

在 Dify 导航页面，前往 工具 > 中国药典（2020版） > 授权配置 填写 API Key。  

![img](../images/api_key.png)  

#### 4. 使用插件工具

![img](../images/plugin_use.png)  
![img](../images/tool_return1.png)
![img](../images/tool_return2.png)  