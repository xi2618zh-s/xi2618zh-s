# 你好，我是 Xiaoyu Zhang 👋

**我做能理解空间、图和文本数据的 AI 系统：LLM Agent 与 RAG、图神经网络和推荐系统。**

瑞典隆德大学 GIS 与遥感硕士 · 河海大学 GIS 学士

🎯 正在寻找 **博士职位** 和 **业界岗位**：AI Agent 与算法开发、AI 算法应用、AI 软件开发、AI 产品等方向，地点包括中国、欧洲和瑞典。

[![Email](https://img.shields.io/badge/Email-xiaoyu__zhang__2026%40163.com-D14836?logo=maildotru&logoColor=white)](mailto:xiaoyu_zhang_2026@163.com)
[![Thesis](https://img.shields.io/badge/硕士论文-Lund%20University-0B2A55)](https://lup.lub.lu.se/student-papers/search/publication/9252377)

[English](README.md) | 简体中文

## 🧩 代表项目

<table>
<tr>
<td width="42%"><a href="https://github.com/xi2618zh-s/geoai-osm-rag-agent"><img src="https://raw.githubusercontent.com/xi2618zh-s/geoai-osm-rag-agent/main/docs/assets/school_coverage.jpg" alt="GeoAI school-coverage analysis"></a></td>
<td>

### [GeoAI](https://github.com/xi2618zh-s/geoai-osm-rag-agent)
基于 OSM 的 RAG Agent，把空间问题转成有依据、经证据校验的 GIS 分析。

205 条 OSM 标签查询 **Recall@1 0.966** · 场景用例 **13/13** · [在线分析](https://xi2618zh-s.github.io/geoai-osm-rag-agent/)

`LLM agent` `RAG` `FAISS` `Ollama` `Flask` `OpenStreetMap`

</td>
</tr>
<tr>
<td width="42%"><a href="https://github.com/xi2618zh-s/sthgnn-disease-surveillance"><img src="https://raw.githubusercontent.com/xi2618zh-s/sthgnn-disease-surveillance/main/docs/assets/architecture.png" alt="STHGNN architecture"></a></td>
<td>

### [STHGNN for Disease Surveillance](https://github.com/xi2618zh-s/sthgnn-disease-surveillance)
硕士论文中的异构时空图神经网络：结合个人、家庭和区域数据，预测瑞典各社区的 COVID-19 住院情况。

隐私安全的公开参考实现 · [论文](https://lup.lub.lu.se/student-papers/search/publication/9252377)

`PyTorch Geometric` `HGT` `GAT` `Transformer` `Explainable AI`

</td>
</tr>
<tr>
<td width="42%"><a href="https://github.com/xi2618zh-s/spatial-graph-recommendation"><img src="https://raw.githubusercontent.com/xi2618zh-s/spatial-graph-recommendation/main/docs/assets/retrieval_recall20.png" alt="Retrieval Recall@20 comparison"></a></td>
<td>

### [Spatial Graph Recommendation](https://github.com/xi2618zh-s/spatial-graph-recommendation)
两阶段 POI 推荐：空间图召回、防时间泄漏的 GBDT 排序和 FAISS 服务。

Recall@20 比 LightGCN 高 **3.45%** · 排序 Recall@20 **0.41 → 0.58**

`PyTorch` `LightGCN` `GBDT` `FAISS` `FastAPI`

</td>
</tr>
<tr>
<td width="42%"><a href="https://github.com/xi2618zh-s/kb-qa-agent"><img src="https://raw.githubusercontent.com/xi2618zh-s/kb-qa-agent/main/docs/assets/agent_loop.png" alt="KB-QA agent loop"></a></td>
<td>

### [KB-QA Agent](https://github.com/xi2618zh-s/kb-qa-agent)
冲突感知的知识库问答：模型驱动 ReAct 循环，程序强制原文引用和数字有据。

DeepSeek 上 **15/15** 用例、**45/45** 次重复运行全部通过

`LLM agent` `ReAct` `Tool calling` `BM25` `Python`

</td>
</tr>
<tr>
<td width="42%"><a href="https://xi2618zh-s.github.io/footprint-vlog-demo/"><img src="https://raw.githubusercontent.com/xi2618zh-s/footprint-vlog-demo/main/docs/assets/00-overview.png" alt="Footprint Vlog prototype"></a></td>
<td>

### [Footprint Vlog](https://github.com/xi2618zh-s/footprint-vlog-demo)
AI 产品概念：按路线组织的旅行 vlog，四种讲法，剪辑可解释。

包含真实异常流程的可点击原型 · [在线演示](https://xi2618zh-s.github.io/footprint-vlog-demo/)

`AI product design` `JavaScript` `Prototype`

</td>
</tr>
</table>

## 🛠 技术栈

- **机器学习与深度学习：** PyTorch · PyTorch Geometric · scikit-learn · GBDT · TensorFlow
- **LLM 应用：** Agents · RAG · tool calling · structured output · Ollama · OpenAI-compatible APIs
- **检索与推荐：** FAISS · BM25 · Sentence Transformers · LightGCN · ranking
- **地理空间：** OpenStreetMap · GeoJSON · Shapely · PyProj · ArcGIS · ENVI
- **工程：** Python · FastAPI · Flask · pytest · GitHub Actions · 另会 C++、C、Java
