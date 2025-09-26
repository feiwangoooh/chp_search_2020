## chp_search_2020

**Author:** feiwangoooh  
**Version:** 0.0.1  
**Type:** tool  
**GithubRepo:** https://github.com/feiwangoooh/chp_search_2020  
**DependentProject:** https://ydz.chp.org.cn/#/main

### Description
- The **"Pharmacopoeia of the People's Republic of China"** is as "Chinese Pharmacopoeia" (ChP), which is organized, formulated and promulgated according to the "Drug Administration Law of the People's Republic of China". The Chinese Pharmacopoeia consists of Part I, Part II, Part III, Part IV and their supplements. Part I includes traditional Chinese medicines, Part II includes chemical drugs, Part III includes biological products and related general technical requirements, and Part IV includes general technical requirements and pharmaceutical excipients.

- **Chinese Pharmacopoeia(2020) Search Tool** is an AI-powered search tool based on vector database technology. This tool uses web crawling techniques to acquire the complete content of the Chinese Pharmacopoeia 2020 edition and stores it in a vector format within the Zilliz Cloud vector database.
Users can search for relevant information in the pharmacopoeia through natural language queries, including traditional Chinese medicine, chemical drugs, biological products, and general technical requirements. The tool employs advanced text embedding models and re-ranking techniques to accurately understand user queries and return the most relevant pharmacopoeia entries.

  
### How It Works

1. **Data Acquisition**: Web crawlers extract the complete content of the Chinese Pharmacopoeia 2020 edition
2. **Vectorization Processing**: Text embedding models convert pharmacopoeia content into vector representations
3. **Storage and Retrieval**: Vector data is stored in the Zilliz Cloud vector database for efficient similarity search
4. **Query Processing**: User queries are vectorized and searched against the database
5. **Result Ranking**: A re-ranking model sorts the retrieved results by relevance and returns the most relevant matches

### Key Features

- Supports search across multiple pharmacopoeia content types including traditional Chinese medicine, chemical drugs, and biological products
- Semantic-based intelligent search that goes beyond simple keyword matching
- Integrated re-ranking model to improve result relevance
- Easy integration into Dify platform AI applications

### Use Cases

- Pharmaceutical research and education
- Drug quality control reference
- Query tool for pharmaceutical industry professionals
- Integration into healthcare-related AI applications


### Configuration

### 1. Apply for an API Key

Apply for an API Key at [API Key](https://bailian.console.aliyun.com/?tab=model#/api-key).

### 2. Get Chinese Pharmacopoeia(2020) Search Tool from Plugin Marketplace

The chp_search_tool could be found at the Plugin Marketplace, please install it.

![img](images/tool1.png)


### 3. Fill in the configuration in Dify

On the Dify navigation page, go to Tools > chp_search_2020 > Authentication to fill in the API Key. 

![img](images/api_key.png)

### 4. Using the tool

![img](images/plugin_use.png)
![img](images/tool_return1.png)
![img](images/tool_return2.png)