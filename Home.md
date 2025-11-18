
```mermaid
flowchart TD
    A[任务类型识别] --> B{任务复杂度判断}
    B -->|复杂任务| C[需求分析、设计、计划]
    B -->|简单任务| D[实施、代码生成、优化]
    
    C --> E[智能路由策略]
    D --> E
    
    E --> F{路由决策}
    F -->|复杂任务| G[效果好的大模型<br/>星火、GPT-4、Claude等<br/>保证效果]
    F -->|简单任务| H[成本低的小模型<br/>DeepSeek、Qwen等<br/>降低成本]
    
    G --> I[模型选择<br/>大小模型组合]
    H --> I
    
    I --> J[成本效果对比]
    J --> K[Token消耗降低30%+]
    J --> L[成本显著降低]
    J --> M[效果保证]
    
    style A fill:#1890ff,stroke:#0050b3,stroke-width:2px,color:#fff
    style E fill:#722ed1,stroke:#531dab,stroke-width:2px,color:#fff
    style G fill:#fa8c16,stroke:#d46b08,stroke-width:2px,color:#fff
    style H fill:#13c2c2,stroke:#08979c,stroke-width:2px,color:#fff
    style I fill:#52c41a,stroke:#389e0d,stroke-width:2px,color:#fff
    style J fill:#f0f7ff,stroke:#1890ff,stroke-width:2px
    style K fill:#e6f7ff,stroke:#1890ff,stroke-width:1px
    style L fill:#fff7e6,stroke:#fa8c16,stroke-width:1px
    style M fill:#f6ffed,stroke:#52c41a,stroke-width:1px
```
