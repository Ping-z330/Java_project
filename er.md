### 保险风险预测系统数据库设计

```mermaid
erDiagram
    USER ||--o{ APPLICATION : "提交"
    APPLICATION ||--|| FEATURE_DATA : "提取"
    FEATURE_DATA ||--o{ PREDICTION_RESULT : "预测"
    MODEL ||--o{ PREDICTION_RESULT : "生成"
    PREDICTION_RESULT ||--o{ AUDIT_LOG : "审核"

    USER {
        int user_id PK "用户ID"
        varchar name "姓名"
        varchar phone "手机号"
        varchar email "邮箱"
        datetime signup_time "注册时间"
    }

    APPLICATION {
        int app_id PK "申请ID"
        int user_id FK "用户ID"
        varchar product_type "产品类型"
        decimal premium_amount "投保金额"
        datetime app_time "申请时间"
        tinyint status "申请状态"
    }

    FEATURE_DATA {
        int feature_id PK "特征ID"
        int app_id FK "申请ID"
        varchar core_features "核心特征"
        varchar feature_weights "特征权重"
    }

    MODEL {
        int model_id PK "模型ID"
        varchar algo_type "算法类型"
        decimal accuracy "准确率"
        decimal auc_value "AUC值"
    }

    PREDICTION_RESULT {
        int result_id PK "结果ID"
        int app_id FK "申请ID"
        int model_id FK "模型ID"
        tinyint risk_level "风险等级"
        decimal risk_score "风险得分"
        varchar risk_factors "风险因子"
    }

    AUDIT_LOG {
        int log_id PK "记录ID"
        int result_id FK "结果ID"
        varchar audit_opinion "审核意见"
        tinyint adjusted_level "调整后等级"
    }
