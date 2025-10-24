
```mermaid
flowchart TD
    Start([输入接口需求]) --> Parse{输入理解<br/>多模态解析}
    
    Parse -->|文本描述| NLP[NLP语义解析<br/>提取关键要素]
    Parse -->|需求文档| Doc[文档智能解析<br/>识别接口相关段落]
    Parse -->|参考接口| Ref[接口对比分析<br/>提取可复用结构]
    Parse -->|代码逆向| Code[代码静态分析<br/>生成接口定义]
    
    NLP --> Extract[要素提取<br/>操作类型、实体对象<br/>输入输出、业务规则]
    Doc --> Extract
    Ref --> Extract
    Code --> Extract
    
    Extract --> Context[上下文增强<br/>检索企业API知识库<br/>获取相似接口案例]
    
    Context --> Generate{AI生成引擎<br/>大模型推理}
    
    Generate --> Basic[生成接口基础信息<br/>URL路径、HTTP方法<br/>版本号、描述]
    Generate --> Request[生成请求参数设计<br/>参数列表、类型、约束<br/>示例数据]
    Generate --> Response[生成响应结构设计<br/>统一格式、业务数据<br/>错误码定义]
    Generate --> Doc2[生成接口文档<br/>字段注释、业务规则<br/>调用示例]
    
    Basic --> Validate[规范校验引擎]
    Request --> Validate
    Response --> Validate
    Doc2 --> Validate
    
    Validate --> Check1[RESTful规范检查<br/>命名、方法、状态码]
    Validate --> Check2[企业规范检查<br/>认证、日志、限流]
    Validate --> Check3[安全性检查<br/>加密、权限、防注入]
    Validate --> Check4[性能检查<br/>分页、缓存设计]
    
    Check1 --> Result{校验结果}
    Check2 --> Result
    Check3 --> Result
    Check4 --> Result
    
    Result -->|通过| Pass[✓ 生成OpenAPI文档<br/>Swagger/Apifox格式]
    Result -->|有建议| Suggest[⚠ 展示优化建议<br/>如: 建议添加缓存]
    Result -->|有错误| Error[✗ 标注问题<br/>提供修正方案]
    
    Pass --> Export[多格式导出<br/>Markdown/JSON/YAML]
    Suggest --> Optimize[一键应用优化<br/>自动修正设计]
    Error --> Optimize
    
    Optimize --> Export
    
    Export --> Integrate[集成输出]
    
    Integrate --> Swagger[Swagger UI展示<br/>在线测试接口]
    Integrate --> Mock[Mock服务生成<br/>前端并行开发]
    Integrate --> CodeGen[代码骨架生成<br/>Controller/Service模板]
    
    Swagger --> Feedback[用户反馈<br/>采纳/修改记录]
    Mock --> Feedback
    CodeGen --> Feedback
    
    Feedback --> Learn[知识库更新<br/>模型持续优化]
    Learn --> End([完成])
    
    style Start fill:#e1f5ff
    style End fill:#e1f5ff
    style Parse fill:#fff4e6
    style Generate fill:#fff4e6
    style Result fill:#fff4e6
    style Pass fill:#e8f5e9
    style Suggest fill:#fff9c4
    style Error fill:#ffebee
    style Learn fill:#f3e5f5
```
