我来为您生成一份全面的 Spark Coding 产品架构图，采用 Mermaid 格式，您可以在支持 Mermaid 的工具中渲染查看：

```mermaid
flowchart TB
    subgraph Client["客户端层 Client Layer"]
        IDE["🖥️ IDE工具<br/>Cursor | Claude Code<br/>iFlyCode | Cline"]
        Browser["🌐 Web浏览器<br/>团队协作界面"]
    end

    subgraph Local["本地层 Local Layer - SparkCode CLI"]
        CLI["⚡ CLI核心引擎<br/>命令行工具"]
        
        subgraph CLIModules["CLI核心模块"]
            SpecParser["📋 规范解析层<br/>OpenSpec解析器"]
            LocalContext["💾 本地上下文管理<br/>代码库 | 文档 | 提示词"]
            MCPClient["🔌 MCP客户端<br/>工具协议适配"]
        end
        
        CLI --> SpecParser
        CLI --> LocalContext
        CLI --> MCPClient
    end

    subgraph Cloud["云端层 Cloud Layer - Spark Coding Platform"]
        APIGateway["🚪 API网关<br/>认证 | 鉴权 | 限流"]
        
        subgraph CoreServices["核心服务层"]
            KnowledgeService["📚 知识管理服务<br/>团队知识库 | 文档管理<br/>版本控制 | 智能检索"]
            AssetService["🎨 资产管理服务<br/>提示词模板库<br/>编码规范库<br/>自定义助手 | 智能体"]
            CollabService["👥 协作服务<br/>团队管理 | 权限控制<br/>项目WIKI | 评论审核"]
            ContextService["🌍 全域上下文服务<br/>跨项目代码理解<br/>API管理 | 工具集成"]
        end
        
        subgraph DataServices["数据服务层"]
            MetricsService["📊 效能分析服务<br/>效能看板 | 数据统计"]
            CostService["💰 成本管理服务<br/>Token追踪 | 成本控制"]
            WorkflowService["⚙️工作流引擎<br/>SDD标准流程"]
        end
        
        APIGateway --> KnowledgeService
        APIGateway --> AssetService
        APIGateway --> CollabService
        APIGateway --> ContextService
        APIGateway --> MetricsService
        APIGateway --> CostService
        APIGateway --> WorkflowService
    end

    subgraph AI["AI服务层 AI Service Layer"]
        ModelGateway["🤖 模型网关<br/>智能调度 | 负载均衡"]
        
        subgraph Models["模型服务"]
            Spark["✨ 星火大模型<br/>主力模型"]
            DeepSeek["🔍 DeepSeek<br/>开源模型"]
            Qwen["💬 通义千问<br/>开源模型"]
            Others["🌟 其他模型<br/>可扩展"]
        end
        
        ModelGateway --> Spark
        ModelGateway --> DeepSeek
        ModelGateway --> Qwen
        ModelGateway --> Others
    end

    subgraph Storage["存储层 Storage Layer"]
        Database[("🗄️ 关系数据库<br/>PostgreSQL/MySQL<br/>用户 | 项目 | 配置")]
        VectorDB[("🧠 向量数据库<br/>Milvus/Pinecone<br/>语义检索")]
        ObjectStorage[("📦 对象存储<br/>S3/OSS<br/>文件 | 资源")]
        Cache[("⚡ 缓存层<br/>Redis<br/>会话 | 热数据")]
    end

    subgraph External["外部集成 External Integration"]
        DevOps["🔧 DevOps工具<br/>Jira | GitLab | Jenkins"]
        Git["📂 代码仓库<br/>GitHub | GitLab"]
        ThirdParty["🔗 第三方服务<br/>邮件 | 通知 | SSO"]
    end

    %% Client连接
    IDE <-->|"MCP协议<br/>本地命令"| CLI
    Browser <-->|"HTTPS<br/>RESTful API"| APIGateway

    %% CLI与Cloud连接
    CLI <-->|"RESTful API<br/>团队同步"| APIGateway
    MCPClient <-->|"MCP协议"| IDE

    %% Cloud与AI连接
    KnowledgeService --> ModelGateway
    AssetService --> ModelGateway
    ContextService --> ModelGateway
    WorkflowService --> ModelGateway

    %% Cloud与Storage连接
    KnowledgeService --> Database
    KnowledgeService --> VectorDB
    AssetService --> Database
    AssetService --> ObjectStorage
    CollabService --> Database
    CollabService --> Cache
    ContextService --> VectorDB
    MetricsService --> Database
    CostService --> Database

    %% External集成
    APIGateway <--> DevOps
    ContextService <--> Git
    CollabService <--> ThirdParty

    %% 样式定义
    classDef clientStyle fill:#E3F2FD,stroke:#1976D2,stroke-width:2px
    classDef localStyle fill:#FFF3E0,stroke:#F57C00,stroke-width:2px
    classDef cloudStyle fill:#E8F5E9,stroke:#388E3C,stroke-width:2px
    classDef aiStyle fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px
    classDef storageStyle fill:#EFEBE9,stroke:#5D4037,stroke-width:2px
    classDef externalStyle fill:#ECEFF1,stroke:#455A64,stroke-width:2px

    class Client,IDE,Browser clientStyle
    class Local,CLI,CLIModules,SpecParser,LocalContext,MCPClient localStyle
    class Cloud,APIGateway,CoreServices,DataServices,KnowledgeService,AssetService,CollabService,ContextService,MetricsService,CostService,WorkflowService cloudStyle
    class AI,ModelGateway,Models,Spark,DeepSeek,Qwen,Others aiStyle
    class Storage,Database,VectorDB,ObjectStorage,Cache storageStyle
    class External,DevOps,Git,ThirdParty externalStyle
```

---

## 📊 架构图说明文档

### 一、整体架构说明

Spark Coding 采用**分层式、模块化、可扩展**的架构设计，分为6大层次：

#### **1. 客户端层（Client Layer）**
- **IDE工具**：通过MCP协议连接SparkCode CLI
- **Web浏览器**：访问Spark Coding Platform的团队协作界面

#### **2. 本地层（Local Layer - SparkCode CLI）**
**核心定位**：轻量级、离线可用的个人开发工具

**三大核心模块**：
- **CLI核心引擎**：命令行交互，处理用户指令
- **规范解析层**：OpenSpec规范的解析和验证
- **本地上下文管理**：管理代码库、文档、提示词等本地资源
- **MCP客户端**：通过Model Context Protocol连接各类AI编程工具

#### **3. 云端层（Cloud Layer - Spark Coding Platform）**
**核心定位**：团队协作和知识管理平台

**核心服务层**：
- **知识管理服务**：团队知识库、文档管理、版本控制、智能检索
- **资产管理服务**：提示词模板库、编码规范库、自定义助手和智能体
- **协作服务**：团队管理、权限控制、项目WIKI、评论审核
- **全域上下文服务**：跨项目代码理解、API管理、工具集成

**数据服务层**：
- **效能分析服务**：效能看板、数据统计和分析
- **成本管理服务**：Token消耗追踪、成本控制
- **工作流引擎**：基于SDD的标准化开发流程

#### **4. AI服务层（AI Service Layer）**
- **模型网关**：智能调度、负载均衡、容错处理
- **多模型支持**：
  - 星火大模型（主力）
  - DeepSeek（开源）
  - 通义千问Qwen（开源）
  - 可扩展接入其他模型

#### **5. 存储层（Storage Layer）**
- **关系数据库**：用户、项目、配置等结构化数据
- **向量数据库**：支持语义检索的向量存储
- **对象存储**：文件、资源等非结构化数据
- **缓存层**：会话管理、热数据缓存

#### **6. 外部集成（External Integration）**
- **DevOps工具**：Jira、GitLab、Jenkins等项目管理和CI/CD工具
- **代码仓库**：GitHub、GitLab等版本控制系统
- **第三方服务**：邮件、通知、SSO单点登录等

---

### 二、核心数据流

#### **🔄 本地开发流程**
```
用户IDE → MCP协议 → SparkCode CLI → 本地上下文 → AI模型（通过Platform）
```

#### **🔄 团队协作流程**
```
用户浏览器 → API网关 → 协作服务 → 知识库/资产库 → 数据库/存储
```

#### **🔄 AI增强流程**
```
请求 → 上下文服务 → 模型网关 → 智能调度 → 多AI模型 → 结果返回
```

---

### 三、核心技术特性

#### **✅ 双端协同**
- CLI可独立使用，无需连接Platform
- CLI + Platform组合使用，发挥最大价值
- 数据本地优先，云端同步可选

#### **✅ 协议标准化**
- **MCP（Model Context Protocol）**：连接各类AI工具
- **RESTful API**：云端服务标准接口
- **OpenSpec**：开源的规范定义标准

#### **✅ 模型中立**
- 多模型统一接入，无厂商锁定
- 智能调度，根据任务选择最优模型
- 支持私有化部署自有模型

#### **✅ 知识资产化**
- 团队知识库持续沉淀
- 规范和模板可复用
- 跨项目经验共享

#### **✅ 安全与权限**
- 细粒度的权限控制
- 数据加密传输和存储
- 支持企业级SSO集成

---

这个架构图完整展示了 Spark Coding 的产品形态、技术架构和核心能力。您可以将其添加到产品介绍文档中，需要我帮您插入到文档的合适位置吗？