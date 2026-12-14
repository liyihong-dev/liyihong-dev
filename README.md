# Hello GitHub Friends 👋

[![GitHub · liyihong-dev](https://img.shields.io/badge/GitHub-liyihong--dev-24292e?style=flat-square&logo=github&logoColor=white)](https://github.com/liyihong-dev)
![AI 应用开发](https://img.shields.io/badge/AI-%E5%BA%94%E7%94%A8%E5%BC%80%E5%8F%91-c44740?style=flat-square)
![Agent × RAG](https://img.shields.io/badge/Agent%20%C3%97%20RAG-c44740?style=flat-square)

---

## I'm 李易虹

- 🎓 **湖北文理学院 · 软件工程本科在读**（2024.09—2028.06）
- 🤖 专注 **AI 应用开发、Agent 工作流与多模态 RAG**。
- 💻 项目实践：[多模态 RAG 知识库智能问答系统](https://github.com/liyihong-dev/multimodal-rag)与[智能招聘管理系统（招聘 Agent）](https://github.com/liyihong-dev/recruitment-agent)。
- 🛠️ 使用 **Python、FastAPI、LangChain、LangGraph、Vue 3**，关注从前端交互到后端流程的完整实现。
- 🏆 **计算机设计大赛省级三等奖、计算机能力挑战赛省级三等奖**，校级二等奖学金。
- 📚 **英语六级（CET-6）457 分**。
- 🎯 求职方向：**AI 应用开发**。

---

## 🛠️ 技术栈 | Tech Stack

| 方向 | 项目所用技术 |
| --- | --- |
| 后端与前端 | `Python` `FastAPI` `Vue 3` `TypeScript` |
| 智能体与检索 | `LangGraph` `LangChain` `MCP` `Milvus` |
| 文档与数据 | `MinerU` `PaddleOCR` `PostgreSQL` `Redis` `MinIO` |

## 🚀 项目 | Projects

### 📚 [多模态 RAG 知识库智能问答系统](https://github.com/liyihong-dev/multimodal-rag)

用户在询问设备型号后追问“它的额定功率是多少？”，系统会结合上文确认型号，从手册中检索参数，并附上原文和相关图表。

- **文档入库**　解析 PDF，将图片摘要、表格内容和正文建立关联，保留对应的原始文件和图片。
- **检索与回答**　并行检索补全后的问题和 HyDE 生成的假设文档，用 RRF 合并结果，重排后生成带来源的回答。

[文档入库](https://github.com/liyihong-dev/multimodal-rag/blob/main/agents/ingest/graph.py)　·　[问答流程](https://github.com/liyihong-dev/multimodal-rag/blob/main/agents/query/graph.py)　·　[评测脚本](https://github.com/liyihong-dev/multimodal-rag/blob/main/eval/ragas_eval.py)

### 🤖 [智能招聘管理系统（招聘 Agent）](https://github.com/liyihong-dev/recruitment-agent)

HR 审批通过后，Agent 查询面试官日历并发送邀约。候选人回信要求改期时，系统会接续之前的对话，重新协商时间。

- **简历与岗位匹配**　提取 PDF 文本，识别扫描件，校验候选人信息，再结合岗位要求生成评分和分析。
- **面试预约**　识别确认、改约和拒绝意图。创建钉钉日程前复查空闲时段和已有预约，减少时间冲突和重复邀约。

[简历解析](https://github.com/liyihong-dev/recruitment-agent/blob/main/backend/agents/resume.py)　·　[招聘 Agent](https://github.com/liyihong-dev/recruitment-agent/blob/main/backend/agents/candidate.py)　·　[日历接口](https://github.com/liyihong-dev/recruitment-agent/blob/main/backend/core/dingtalk.py)

---

项目代码已按提供的源码包重新整理上传，运行步骤与配置模板见各项目 README。智能招聘项目保留了知了课堂课程来源说明。
