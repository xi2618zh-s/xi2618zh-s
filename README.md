# Hi, I'm Xiaoyu Zhang 👋

**I build AI systems that reason over spatial, graph and text data: LLM agents and RAG, graph neural networks, and recommender systems.**

MSc in GIS & Remote Sensing, Lund University (Sweden) · BSc in GIS, Hohai University (China)

🎯 Open to **PhD positions** and **industry roles** in AI agent and algorithm development, applied machine learning, AI software engineering and AI product, in China, Europe and Sweden.

[![Email](https://img.shields.io/badge/Email-xiaoyu__zhang__2026%40163.com-D14836?logo=maildotru&logoColor=white)](mailto:xiaoyu_zhang_2026@163.com)
[![Thesis](https://img.shields.io/badge/MSc%20thesis-Lund%20University-0B2A55)](https://lup.lub.lu.se/student-papers/search/publication/9252377)

English | [简体中文](README.zh-CN.md)

## 🧩 Featured projects

<table>
<tr>
<td width="42%"><a href="https://github.com/xi2618zh-s/geoai-osm-rag-agent"><img src="https://raw.githubusercontent.com/xi2618zh-s/geoai-osm-rag-agent/main/docs/assets/school_coverage.jpg" alt="GeoAI school-coverage analysis"></a></td>
<td>

### [GeoAI](https://github.com/xi2618zh-s/geoai-osm-rag-agent)
OSM RAG agent that turns spatial questions into grounded, evidence-checked GIS analysis.

**Recall@1 0.966** on 205 OSM tag queries · **13/13** scenario cases · [Live analysis](https://xi2618zh-s.github.io/geoai-osm-rag-agent/)

`LLM agent` `RAG` `FAISS` `Ollama` `Flask` `OpenStreetMap`

</td>
</tr>
<tr>
<td width="42%"><a href="https://github.com/xi2618zh-s/sthgnn-disease-surveillance"><img src="https://raw.githubusercontent.com/xi2618zh-s/sthgnn-disease-surveillance/main/docs/assets/architecture.png" alt="STHGNN architecture"></a></td>
<td>

### [STHGNN for Disease Surveillance](https://github.com/xi2618zh-s/sthgnn-disease-surveillance)
Heterogeneous spatiotemporal GNN from my MSc thesis: forecasting COVID-19 hospital care for Swedish neighbourhoods from individual, household and area data.

Public, privacy-safe reference implementation · [Thesis](https://lup.lub.lu.se/student-papers/search/publication/9252377)

`PyTorch Geometric` `HGT` `GAT` `Transformer` `Explainable AI`

</td>
</tr>
<tr>
<td width="42%"><a href="https://github.com/xi2618zh-s/spatial-graph-recommendation"><img src="https://raw.githubusercontent.com/xi2618zh-s/spatial-graph-recommendation/main/docs/assets/retrieval_recall20.png" alt="Retrieval Recall@20 comparison"></a></td>
<td>

### [Spatial Graph Recommendation](https://github.com/xi2618zh-s/spatial-graph-recommendation)
Two-stage POI recommender: spatial graph retrieval, leakage-safe GBDT ranking and FAISS serving.

**+3.45%** Recall@20 over LightGCN · ranking Recall@20 **0.41 → 0.58**

`PyTorch` `LightGCN` `GBDT` `FAISS` `FastAPI`

</td>
</tr>
<tr>
<td width="42%"><a href="https://github.com/xi2618zh-s/kb-qa-agent"><img src="https://raw.githubusercontent.com/xi2618zh-s/kb-qa-agent/main/docs/assets/agent_loop.png" alt="KB-QA agent loop"></a></td>
<td>

### [KB-QA Agent](https://github.com/xi2618zh-s/kb-qa-agent)
Conflict-aware knowledge-base QA: the model drives a ReAct loop, the code enforces verbatim citations and grounded numbers.

**15/15** cases and **45/45** repeated runs pass with DeepSeek

`LLM agent` `ReAct` `Tool calling` `BM25` `Python`

</td>
</tr>
<tr>
<td width="42%"><a href="https://xi2618zh-s.github.io/footprint-vlog-demo/"><img src="https://raw.githubusercontent.com/xi2618zh-s/footprint-vlog-demo/main/docs/assets/00-overview.png" alt="Footprint Vlog prototype"></a></td>
<td>

### [Footprint Vlog](https://github.com/xi2618zh-s/footprint-vlog-demo)
AI product concept: a route-based travel vlog with four narrative modes and explainable edits.

Clickable prototype with real failure flows · [Live demo](https://xi2618zh-s.github.io/footprint-vlog-demo/)

`AI product design` `JavaScript` `Prototype`

</td>
</tr>
</table>

## 🛠 Tech stack

- **ML & deep learning:** PyTorch · PyTorch Geometric · scikit-learn · GBDT · TensorFlow
- **LLM applications:** Agents · RAG · tool calling · structured output · Ollama · OpenAI-compatible APIs
- **Retrieval & recommendation:** FAISS · BM25 · Sentence Transformers · LightGCN · ranking
- **Geospatial:** OpenStreetMap · GeoJSON · Shapely · PyProj · ArcGIS · ENVI
- **Engineering:** Python · FastAPI · Flask · pytest · GitHub Actions · also C++, C, Java
