# ANTIGRAVITY.md — 「南焦光年」技术开发与辅助编程指南

> **项目名称**：南焦光年 · 校园摄影师数字档案与信用撮合平台（华南师范大学 创业训练项目）
> **技术负责人**：曾钜涵（人工智能学院 · 人工智能专业）
> **文档用途**：本文件既是曾钜涵全周期开发的技术蓝图，也是后续在 Antigravity 等 AI 编程工具中协作写代码时的**核心上下文规范（Project Memory & Engineering Spec）**。所有架构决策严格对齐《项目申请书》承诺、3000 元预算约束与《个人信息保护法》合规红线。

---

## 1. 项目边界与不可违背的技术铁律（Hard Constraints）

AI 编程助手或开发者在编写任何模块代码前，**必须遵守以下 6 条底线**：

1. **绝不碰资金池（Zero Fund-Pool Policy）**：平台仅做 O2O 信息撮合与信用存证，**禁止**开发任何余额钱包、代收代付、定金托管或资金分账逻辑；费用由买卖双方线下自行结算。
2. **只验不存、不落库（PIPL 最小必要原则）**：学生证、校园卡、学信网报告等敏感证件原图及身份证号/学号明文**严禁长期落库**。仅允许在临时缓存中完成 OCR 或人工审核，审核动作完成瞬间必须调用云函数**物理删除原图并擦除明文**，数据库只留存认证等级、学校标识与不可逆加盐哈希（`identity_hash`）。
3. **严禁未成年人注册**：认证校验环节必须解析出生日期或学年/年龄承诺，未满 18 周岁直接拦截注册。
4. **全表多校租户隔离（`school_id` Everywhere）**：所有核心业务集合（用户、作品、档期、需求、订单、评价、套餐）**必须携带 `school_id` 字段**（首年默认 `SCNU`），以零重构成本支撑第二年“校园合伙人 + SaaS”多校扩张。
5. **客户端零信任（Server-Side Authority）**：时间戳存证、文件哈希计算、信用分重算、反作弊降权、10% 抽检入队、权限校验等关键逻辑**严禁在小程序前端执行**，必须统一收口至微信云函数（Serverless）。
6. **3000 元年度预算硬约束**：严禁引入高成本常驻 GPU 服务器、商业 SaaS 订阅或未压缩的原图直传，严格执行前端图片压缩 + 微信云开发 Serverless 轻量化方案。

---

## 2. 技术栈选型与预算控制

### 2.1 推荐技术栈（对齐申报书：微信云开发 + 低代码/轻量运维）

| 层级 | 选型方案 | 选型理由 |
| :--- | :--- | :--- |
| **小程序端** | 微信小程序原生开发（TypeScript）+ **TDesign Weixin**（或 Vant Weapp） | 原生兼容性最好、无跨端编译坑、直接复用微信云开发 SDK，符合大创软著源代码规范。 |
| **后端与数据库** | **微信云开发（CloudBase）**：云函数（Node.js 18+）+ 云数据库（NoSQL/JSON）+ 云存储 | 免自建服务器、免复杂域名与 HTTPS 运维、天然携带微信 `OPENID` 鉴权，1 人可全栈维护。 |
| **管理后台** | **CloudBase CMS（低代码内容管理）** 或 **小程序内嵌管理员工作台** | 零成本实现双证人工审核、10% 抽检队列、纠纷调解台与作品下架，贴合申报书“低代码”定位。 |
| **内容合规与安全** | 微信官方 `security.msgSecCheck` / `security.mediaCheckAsync` | 免费调用，防止上传违规图片或涉敏文案导致小程序被微信封禁。 |
| **OCR 辅助（L2）** | 腾讯云通用文字识别 / 学信网在线验证码解析（按量免费额度优先） | 腾讯云 OCR 每月提供免费调用额度，首年 100 名摄影师校验成本近乎为 0。 |
| **原型设计工具** | Figma / 墨刀 / 即时设计 | 答辩前输出核心页面高保真交互图（供何昇龙答辩演示与前端切图对齐）。 |

### 2.2 3000 元技术预算精算分配

- **微信云开发基础套餐**（含云函数、数据库、CDN 流量与云存储）：约 200 ~ 600 元/年（按实际活跃度阶梯升配，首年 800~5000 用户基础版完全够用）。
- **小程序认证 / 备案及域名预留**：个人主体小程序免认证费；若后期注册个体工商户/企业主体开通认证与服务号，预留 300 ~ 600 元 + 域名约 100 元/年。
- **实名/OCR 接口按量调用与短信通知**：优先吃满免费额度，预留 300 ~ 500 元。
- **软著加急/代理或备用云存储扩容冗余**：预留约 1000 ~ 1500 元应急。

---

## 3. 系统总体架构与目录规范

### 3.1 总体架构图

```mermaid
flowchart TB
    subgraph Client["微信小程序端（C端 / B端社团 / 摄影师 / 管理员入口）"]
        UI_Archive["数字档案库 & 档期日历"]
        UI_Match["风格标签检索 & 需求大厅"]
        UI_Order["双向订单卡 & 存证评价"]
        UI_Auth["三级实名认证 & 注销隐私中心"]
    end

    subgraph Cloud["微信云开发 CloudBase（Serverless 逻辑与安全边界）"]
        CF_Auth["auth-service\n(CAS预留 / OCR / 人工审核 / 阅后即焚 / 注销)"]
        CF_Match["match-engine\n(标签相似度计算 / 档期过滤 / 信用排序)"]
        CF_Order["order-trust-service\n(订单状态机 / 服务端时间戳+SHA256存证)"]
        CF_Credit["credit-antifraud\n(1.0/0.3权重计分 / 设备风控 / 10%抽检)"]
        CF_Admin["admin-ops\n(多校RBAC / 审核销毁 / 调解仲裁)"]
    end

    subgraph Storage["数据与存储层（全集合 school_id 租户隔离）"]
        DB[("CloudBase NoSQL\nusers / portfolios / orders\ndelivery_evidences / reviews")]
        OSS[("云存储 CDN\n(作品压缩图 + 水印图)")]
        TMP[("临时隔离目录 /tmp-verify/\n(审完即删，禁止公开读)")]
    end

    UI_Auth --> CF_Auth
    UI_Archive --> CF_Match
    UI_Match --> CF_Match
    UI_Order --> CF_Order
    UI_Order --> CF_Credit
    CF_Auth --> TMP
    CF_Auth --> DB
    CF_Match --> DB
    CF_Order --> DB
    CF_Order --> OSS
    CF_Credit --> DB
    CF_Admin --> DB
    CF_Admin --> TMP
```

### 3.2 推荐项目目录结构

```text
nanjiao-lightyear/
├── miniprogram/                    # 微信小程序前端
│   ├── app.ts / app.json / app.wxss
│   ├── components/                 # 公共业务组件
│   │   ├── photographer-card/      # 摄影师档案卡片（含信用分、标签、认证徽章）
│   │   ├── schedule-calendar/      # 自主档期日历组件（可约/忙碌/已约）
│   │   ├── order-card/             # 双向订单卡状态展示组件
│   │   ├── style-tag-picker/       # 风格标签多选器
│   │   └── consent-modal/          # 个保法/版权单独同意弹窗
│   ├── pages/
│   │   ├── home/                   # 首页：风格标签筛选 + 推荐摄影师瀑布流
│   │   ├── portfolio-detail/       # 摄影师数字档案主页（作品/器材/评价/档期）
│   │   ├── demand-hall/            # 需求大厅（C端约拍 + B端社团阶梯套餐）
│   │   ├── order-list/             # 订单列表与全链路状态追踪
│   │   ├── order-detail/           # 双向订单卡确认 / 交付存证 / 评价 / 调解入口
│   │   ├── auth-verify/            # 三级实名认证引导页
│   │   ├── profile/                # 个人中心（摄影师工作台 / 毕业身份切换 / 注销）
│   │   └── admin-panel/            # 轻量管理员后台（双证审核 / 抽检 / 调解）
│   ├── services/                   # 云函数调用封装（按模块拆分）
│   └── utils/                      # 图片压缩、脱敏、设备指纹摘要工具
├── cloudfunctions/                 # 微信云函数（Node.js）
│   ├── auth-service/               # 实名认证、OCR校验、审核销毁、账号注销
│   ├── portfolio-service/          # 作品集CRUD、水印/压缩、档期管理、身份迁移
│   ├── match-engine/               # 风格标签内容相似度匹配与推荐排序
│   ├── order-trust-service/        # 双向订单卡状态机、时间戳+SHA256存证
│   ├── credit-antifraud/           # 加权信用分计算、同设备/频次反作弊、10%抽检
│   └── admin-ops/                  # 管理员RBAC校验、抽检处理、纠纷仲裁
├── docs/                           # 软著文档、API契约、原型截图、答辩素材
└── ANTIGRAVITY.md                  # 本技术指导规范
```

---

## 4. 数据库 Schema 设计（CloudBase NoSQL）

> **设计原则**：所有集合必须包含 `school_id`（字符串，如 `"SCNU"`）和 `created_at` / `updated_at`（服务端 `db.serverDate()`）。所有写操作原则上通过云函数执行，前端数据库权限设为 `{"read": "doc._openid == auth.openid", "write": false}` 或按业务最小开放。

### 4.1 `users`（用户与摄影师基础表）
```json
{
  "_id": "string",
  "_openid": "string",
  "school_id": "SCNU",
  "campus": "大学城校区 | 石牌校区 | 南海校区 | 汕尾校区",
  "nickname": "string",
  "avatar_url": "string",
  "roles": ["client", "photographer", "club_admin", "campus_mediator", "partner_admin"],
  "career_stage": "student | youth_alumni",   // 核心资产机制：毕业后转为 youth_alumni，档案永久保留
  "verify_status": "unverified | pending | verified | rejected",
  "verify_level": 0,                          // 0=未认证, 1=校内CAS, 2=学信网OCR, 3=双证人工复核
  "identity_hash": "sha256(salt + real_id)",  // 唯一索引，防重复注册/小号刷单，绝不存明文
  "is_adult_verified": true,                  // 严禁未成年人注册校验位
  "photographer_profile": {
    "bio": "string",
    "gear_list": ["Sony A7M4", "50mm F1.4"],
    "style_tags": ["日系", "毕业照", "情绪感"],
    "price_range": { "min": 80, "max": 200 },
    "vip_expire_at": "Date | null",           // 9.9元/月增值权益开关（置顶/高级模板/去水印名片）
    "credit_score": 5.0,                      // 贝叶斯加权信用分
    "completed_orders": 0,
    "on_time_rate": 1.0
  },
  "is_deleted": false,
  "created_at": "serverDate",
  "updated_at": "serverDate"
}
```

### 4.2 `verify_tickets`（临时认证审核工单 — 阅后即焚表）
```json
{
  "_id": "string",
  "_openid": "string",
  "school_id": "SCNU",
  "verify_type": "cas | chsi_ocr | dual_card_manual",
  "temp_file_ids": ["cloud://xxx/tmp-verify/uid_card1.jpg"], // 审核结束瞬间云函数立即 deleteFile 并置空 []
  "status": "pending | approved | rejected",
  "reviewer_openid": "string | null",
  "reject_reason": "string | null",
  "purged_at": "Date | null",                 // 记录原图物理销毁时间，用于合规审计
  "created_at": "serverDate"
}
```

### 4.3 `consent_logs`（个保法单独同意与版权签署日志）
```json
{
  "_id": "string",
  "_openid": "string",
  "consent_type": "privacy_pipl | adult_confirm | original_copyright | portrait_license",
  "doc_version": "v1.0",
  "target_id": "order_id 或 portfolio_id",
  "agreed_at": "serverDate"
}
```

### 4.4 `portfolios`（摄影师数字档案作品集）
```json
{
  "_id": "string",
  "photographer_openid": "string",
  "school_id": "SCNU",
  "title": "石牌秋日胶片人像",
  "style_tags": ["复古", "胶片", "人像"],      // 核心检索标签
  "scene_category": "毕业照 | 个人写真 | 证件照 | 活动跟拍",
  "images": [
    {
      "thumb_url": "string",                  // 列表页压缩图（宽≤600px，省流量）
      "display_url": "string",                // 详情页带水印压缩图（宽≤1280px）
      "width": 1080,
      "height": 1440
    }
  ],
  "copyright_consent_id": "string",           // 关联《原创授权协议》签署记录
  "portrait_consent_id": "string",            // 关联《肖像权许可》签署记录
  "image_embedding": [],                      // 二期AI升级预留：512维多模态视觉向量（如CLIP）
  "audit_status": "approved | pending | rejected",
  "is_pinned": false,                         // 会员置顶权益位
  "created_at": "serverDate"
}
```

### 4.5 `schedules`（摄影师自主档期日历）
```json
{
  "_id": "string",
  "photographer_openid": "string",
  "school_id": "SCNU",
  "date": "2027-05-20",                       // YYYY-MM-DD
  "slots": {
    "morning": "available | busy | booked",
    "afternoon": "available | busy | booked",
    "evening": "available | busy | booked"
  },
  "order_refs": { "afternoon": "order_id" }
}
```

### 4.6 `demands`（C端约拍需求 & B端社团阶梯套餐需求）
```json
{
  "_id": "string",
  "publisher_openid": "string",
  "school_id": "SCNU",
  "demand_type": "C_personal | B_club_event",
  "package_tier": "custom | club_basic_200 | club_gala_800", // 对齐申报书阶梯式跟拍套餐
  "title": "国际商学院迎新晚会跟拍",
  "expected_date": "2027-09-25",
  "time_slot": "evening",
  "campus": "南海校区",
  "style_tags": ["活动跟拍", "纪实", "夜景"],
  "budget_min": 500,
  "budget_max": 800,
  "status": "open | matched | closed",
  "created_at": "serverDate"
}
```

### 4.7 `orders`（双向订单卡核心状态表）
```json
{
  "_id": "string",
  "school_id": "SCNU",
  "order_type": "C_personal | B_club_event",
  "client_openid": "string",
  "photographer_openid": "string",
  "shoot_date": "2027-05-20",
  "time_slot": "afternoon",
  "location": "华师石牌校区行政楼草坪（校内公共场所）",
  "agreed_price": 120,                        // 仅记录双方约定金额，不走平台资金流
  "style_tags": ["毕业照", "日系"],
  "deliverables_desc": "精修9张+底片全送，7天内交付",
  "status": "PENDING_CONFIRM | CONFIRMED | DELIVERED | COMPLETED | DISPUTED | CANCELLED",
  "client_confirmed_at": "serverDate | null",
  "photographer_confirmed_at": "serverDate | null",
  "agreement_consent_ids": ["id1", "id2"],    // 电子约拍与肖像协议签署ID
  "evidence_id": "string | null",             // 关联 delivery_evidences 不可篡改存证
  "is_sampled_for_audit": false,              // 10%抽检标记
  "created_at": "serverDate",
  "updated_at": "serverDate"
}
```

### 4.8 `delivery_evidences`（交付时间戳与哈希存证表 — 仅新增、不可改删）
```json
{
  "_id": "string",
  "order_id": "string",
  "school_id": "SCNU",
  "photographer_openid": "string",
  "client_openid": "string",
  "delivery_sample_urls": ["cloud://xxx/evidences/sample1.jpg"], // 交付样片缩略图/凭证
  "file_hashes": ["sha256_hex_1"],                               // 云端读取文件Buffer计算的SHA-256
  "server_timestamp": 1795000000000,                             // 服务端UTC毫秒时间戳
  "evidence_digest": "sha256(order_id|p_id|c_id|ts|file_hashes)",// 综合防篡改摘要
  "created_at": "serverDate"
}
```

### 4.9 `reviews`（带差异权重与反作弊标记的双向评价表）
```json
{
  "_id": "string",
  "order_id": "string",
  "school_id": "SCNU",
  "from_openid": "string",
  "to_openid": "string",
  "direction": "client_to_photographer | photographer_to_client",
  "rating_overall": 5,
  "rating_punctuality": 5,                    // 对齐调研：B端60.6%最看重按时到场
  "rating_quality": 5,                        // 对齐调研：C端70.9%最看重成片符合预期
  "comment": "string",
  "has_delivery_evidence": true,              // 是否有完整双向确认+交付存证
  "base_weight": 1.0,                         // 1.0（完整闭环）或 0.3（纯文字无凭证）
  "risk_penalty_factor": 1.0,                 // 反作弊降权系数：正常1.0，命中风险降至0.1或0.0
  "effective_weight": 1.0,                    // base_weight * risk_penalty_factor
  "device_fingerprint_hash": "string",        // 脱敏设备摘要，用于同设备互评检测
  "risk_flags": [],                           // e.g. ["SAME_DEVICE", "BURST_REVIEWS", "REPEAT_PAIR"]
  "created_at": "serverDate"
}
```

### 4.10 `audit_sampling_queue`（10% 反作弊抽检队列） & `disputes`（校园调解员仲裁单）
- `audit_sampling_queue`：`order_id`, `school_id`, `client_openid`, `photographer_openid`, `status` (`pending | verified_real | flagged_fake`), `operator_note`, `created_at`。
- `disputes`：`order_id`, `school_id`, `initiator_openid`, `reason_type` (`late_delivery | quality_mismatch | no_show | price_dispute`), `chat_screenshots`, `evidence_id`, `mediator_openid`, `resolution`, `status` (`open | mediating | resolved`)。

---

## 5. 六大核心模块逐点实现方案

### 模块 1：三级实名认证与《个保法》“只验不存”合规引擎 (`auth-service`)

#### 对应申报书要求
- 三级认证：L1 校内统一认证（CAS 主）→ L2 学信网报告 OCR 校验（辅）→ L3 学生证+校园卡双证人工复核（MVP 兜底）。
- 合规四原则：单独同意、只验不存不落库、加密与访问控制、注销即删除；严禁未成年人注册。

#### 逐点实现方式
1. **单独同意与年龄前置拦截**：
   - 前端打开认证页先弹出 `consent-modal`，独立勾选《隐私政策（实名认证专项）》与《年满 18 周岁承诺》，点击同意后调用 `auth-service.recordConsent` 写入 `consent_logs`。
   - 解析证件/学信网出生年份或入学年份，若 `currentAge < 18`，云函数直接返回 `ERR_MINOR_FORBIDDEN` 并中止流程。
2. **三级认证策略模式（Strategy Pattern）**：
   - **L3 双证人工复核（MVP 1-3月首要落地）**：
     - 用户上传学生证+校园卡至**私有只写目录** `tmp-verify/{openid}_{ts}.jpg`（配置存储安全规则：仅管理员与云函数可读，禁止公网 URL 访问）。
     - 生成 `verify_tickets` 工单，BD/运营人员在 `admin-panel` 查看并核验后，点击“通过”并输入脱敏后的学校+学号（云函数内计算 `identity_hash = sha256(ENV_SALT + school_id + student_no)`）。
     - **阅后即焚核心动作**：审批接口在同一事务流程中，立即调用 `cloud.deleteFile({ fileList: ticket.temp_file_ids })` 物理删除证件照片，清空 `temp_file_ids = []`，写入 `purged_at`，更新 `users.verify_level = 3`。
     - **兜底定时清理（Cron Trigger）**：配置云函数定时触发器，每 24 小时扫描一次超过 72 小时未审或已审未删的 `tmp-verify/` 文件，强制清理，杜绝证件残留。
   - **L2 学信网报告校验（辅）**：
     - 支持用户输入学信网 16 位在线验证码或上传报告截图 -> 云函数内存流式调用腾讯云 OCR 提取“姓名、学校、出生日期、学籍状态（在籍）” -> 校验通过后直接生成 `identity_hash` 并立刻销毁临时图片，更新 `verify_level = 2`。
   - **L1 校内统一身份认证（CAS 适配器预留）**：
     - 封装 `casAdapter.ts` 接口（标准 CAS `serviceValidate` Ticket 校验协议）。因对接高校信息中心通常需要学院公函与安全测评周期，MVP 阶段以 L3 + L2 立刻跑通冷启动，待信息中心授权后零改动切换配置启用 L1，更新 `verify_level = 1`。
3. **账号注销与级联删除 (`auth-service.deleteAccount`)**：
   - 检查是否存在进行中的 `CONFIRMED / DISPUTED` 订单（有则提示先处理完毕）。
   - 执行级联清理：物理删除 `portfolios` 作品集与云存储文件、删除 `schedules`、清空 `users` 表个人资料与 `identity_hash`（标记 `is_deleted: true`）、将历史 `orders` 中该用户的可读展示名匿名化为“已注销用户”。

---

### 模块 2：摄影师数字档案库、自主档期日历与“档案跟着人走” (`portfolio-service`)

#### 对应申报书要求
- 结构化作品展示空间、上传前强制版权与肖像权确认、档期日历保障自主权、毕业后转为“青年摄影师”永久沉淀资产、9.9元/月增值权益预留。

#### 逐点实现方式
1. **作品上传流水线（压缩 + 安全审核 + 水印 + 版权留痕）**：
   - **前端压缩**：上传前通过 `wx.compressImage` 或 `<canvas>` 将图片长边限制在 `1280px`（质量 0.8），同时生成 `480px` 缩略图，单张控制在 `150KB ~ 300KB` 以内，将云存储与 CDN 流量成本压低 85% 以上。
   - **版权强勾选**：未勾选《原创授权协议》《肖像权许可》时提交按钮置灰；提交时同步写入 `consent_logs` 并把返回的 `consent_id` 绑定到 `portfolios`。
   - **微信内容安全异步检测**：云函数调用 `openapi.security.mediaCheckAsync` 扫描涉黄涉政风险，通过后置为 `audit_status: 'approved'`。
   - **防盗水印策略**：非会员摄影师的作品展示图通过腾讯云数据万象（CI）URL 参数或小程序前端半透明水印层叠加“南焦光年 · @摄影师昵称”防盗水印；会员（`vip_expire_at > now`）开放“去水印名片”与高级主页模板样式开关。
2. **自主档期日历组件 (`schedule-calendar`)**：
   - 摄影师可按月/周视图点击某天的“早/午/晚”三个时段，自由切换 `available（可约）` / `busy（忙碌）`；当某时段关联到 `CONFIRMED` 订单时自动锁定为 `booked（已约）`，防止撞单。
   - 需求方在摄影师主页可直接看到未来 30 天可约绿点，点击即带入日期发起双向订单卡。
3. **“档案跟着人走”身份迁移**：
   - 每年 6 月毕业季，引导毕业摄影师在个人中心一键切换 `career_stage: 'student' -> 'youth_alumni'`（徽章由“华师在校认证”升级为“华师校友·青年摄影师”），关联的所有 `portfolios`、`reviews`、`credit_score` 全部无损保留，彻底打破校园项目“毕业即清零”困局。

---

### 模块 3：风格标签检索引擎与 AI 多模态演进 (`match-engine`)

#### 对应申报书要求
- MVP 阶段引入“基于风格标签的内容相似度匹配”，支持按风格标签（日系、复古、情绪感等）精准检索与撮合，降低搜寻成本；后续引入多模态图像向量。

#### 逐点实现方式
1. **标准化风格标签词典（Controlled Vocabulary）**：
   - 预设三级可控标签体系（避免用户乱填导致无法匹配）：
     - **风格调性**：日系清新、复古胶片、情绪感、法式轻奢、港风夜景、极简高级、国风古韵
     - **拍摄场景**：毕业照、个人写真、校园情侣、证件照、晚会跟拍、会议纪实、军训/运动会
     - **交付特色**：底片全送、引导摆姿、精修快出、自带道具/补光灯
2. **MVP 综合匹配打分算法（云函数毫秒级计算）**：
   - 当需求方输入目标标签集合 $T_q$、目标日期 $D_q$、预算区间 $[B_{min}, B_{max}]$ 与校区 $C_q$ 时：
     1. **硬过滤层**：筛选 `school_id == currentSchool`、`verify_status == 'verified'`、且目标日期档期非 `busy/booked` 的摄影师候选集。
     2. **标签内容相似度（加权余弦相似度）**：将摄影师各作品集标签频率聚合为 TF-IDF 权重向量 $\mathbf{v}_p$，需求标签构建查询向量 $\mathbf{v}_q$：
        $$\text{Sim}_{\text{tag}}(q, p) = \frac{\mathbf{v}_q \cdot \mathbf{v}_p}{\|\mathbf{v}_q\| \|\mathbf{v}_p\|}$$
     3. **多因子综合排序分**：
        $$\text{Score}(q, p) = 0.45 \cdot \text{Sim}_{\text{tag}} + 0.25 \cdot \text{Norm}(\text{CreditScore}_p) + 0.15 \cdot \text{BudgetOverlap} + 0.10 \cdot \mathbb{I}(\text{SameCampus}) + 0.05 \cdot \text{VipBoost}$$
        *(注：会员置顶 `VipBoost` 严格限制权重上限为 0.05 或独立“精选推荐”坑位，确保信用分与风格匹配度仍占主导，避免“花钱买排名破坏信任”)*。
3. **二期 AI 多模态向量平滑演进（人工智能专业亮点）**：
   - `portfolios` 已预留 `image_embedding: number[]` 字段。
   - 二期可挂载轻量云端推理服务（如微信云托管运行量化版 `Chinese-CLIP` 或调用多模态 Embedding API），在摄影师上传样片时异步提取图像向量，支持用户上传“参考样图”实现**以图搜摄影师**（计算参考图向量与作品库向量的余弦相似度，叠加在 `Score` 中）。

---

### 模块 4：双向订单卡、时间戳哈希存证与反作弊信用闭环 (`order-trust-service` & `credit-antifraud`)

#### 对应申报书要求
- 解决“无资金流如何防刷单、防扯皮”：双向订单卡 + 不可篡改时间戳与文件哈希存证 + 评价权重差异（1.0 vs 0.3）+ 同设备/集中评价降权 + 10% 随机抽检 + 校园调解员。

#### 逐点实现方式
1. **双向订单卡状态机（严防单方面伪造订单）**：
   ```mermaid
   stateDiagram-v2
       [*] --> PENDING_CONFIRM: 需求方/摄影师发起订单卡
       PENDING_CONFIRM --> CONFIRMED: 另一方核对时间/地点/价格并签署电子协议\n(自动锁定档期日历)
       PENDING_CONFIRM --> CANCELLED: 超时24h未确认或任一方取消
       CONFIRMED --> DELIVERED: 摄影师上传交付样片/凭证\n(云端生成时间戳+SHA256不可篡改存证)
       DELIVERED --> COMPLETED: 需求方确认收片(或超7天无异议自动完成)\n(触发10%随机抽检队列)
       CONFIRMED --> DISPUTED: 爽约/临时加价发起调解
       DELIVERED --> DISPUTED: 交片延期/成片严重不符发起调解
       DISPUTED --> COMPLETED: 校园调解员依据存证完成仲裁
       COMPLETED --> [*]: 双方互评(按1.0/0.3权重重算信用分)
   ```
2. **服务端不可篡改时间戳与文件哈希存证（核心代码范式）**：
   ```javascript
   // cloudfunctions/order-trust-service/deliverEvidence.js
   const crypto = require('crypto');
   const cloud = require('wx-server-sdk');

   async function createDeliveryEvidence({ orderId, photographerOpenId, fileIds }) {
     const db = cloud.database();
     const order = (await db.collection('orders').doc(orderId).get()).data;
     if (!order || order.photographer_openid !== photographerOpenId || order.status !== 'CONFIRMED') {
       throw new Error('ILLEGAL_ORDER_STATE');
     }

     // 1. 服务端直接下载云存储文件流计算真实 SHA-256，防止客户端伪造哈希
     const fileHashes = [];
     for (const fileID of fileIds) {
       const res = await cloud.downloadFile({ fileID });
       const hash = crypto.createHash('sha256').update(res.fileContent).digest('hex');
       fileHashes.push(hash);
     }

     // 2. 使用服务端可信时间戳生成综合存证摘要
     const serverTs = Date.now();
     const rawPayload = `${orderId}|${order.school_id}|${order.photographer_openid}|${order.client_openid}|${serverTs}|${fileHashes.join(',')}`;
     const evidenceDigest = crypto.createHash('sha256').update(rawPayload).digest('hex');

     // 3. 写入只读存证集合（安全规则禁止任何 update/delete）
     const evRes = await db.collection('delivery_evidences').add({
       data: {
         order_id: orderId,
         school_id: order.school_id,
         photographer_openid: order.photographer_openid,
         client_openid: order.client_openid,
         delivery_sample_urls: fileIds,
         file_hashes: fileHashes,
         server_timestamp: serverTs,
         evidence_digest: evidenceDigest,
         created_at: db.serverDate()
       }
     });

     // 4. 推进订单状态至 DELIVERED
     await db.collection('orders').doc(orderId).update({
       data: { status: 'DELIVERED', evidence_id: evRes._id, updated_at: db.serverDate() }
     });
     return { evidenceId: evRes._id, evidenceDigest, serverTs };
   }
   ```
3. **评价权重差异 + 反作弊降权 + 贝叶斯信用分算法**：
   - **基础权重**：订单存在有效 `evidence_id` 且买卖双方均确认的评价 `base_weight = 1.0`；纯文字/无交付凭证评价 `base_weight = 0.3`。
   - **三类自动化反作弊规则（写入 `risk_flags` 并乘以 `risk_penalty_factor`）**：
     1. **同设备互评检测**：小程序端将 `brand + model + system + screenWidth + screenHeight` 拼装后单向哈希作为 `device_fingerprint_hash` 上报；若评价者与被评价者在近 7 天内使用完全相同的设备指纹，触发 `SAME_DEVICE`，`risk_penalty_factor = 0.0`（完全不计分并标记人工复核）。
     2. **短时集中刷评检测**：同一摄影师在 24 小时内收到超过 5 条评价（非大型社团活动单），触发 `BURST_REVIEWS`，超出部分 `risk_penalty_factor = 0.2`。
     3. **高频重复互评检测**：同一对 `(client_openid, photographer_openid)` 在 30 天内重复互评超过 2 次，第 3 次起触发 `REPEAT_PAIR`，`risk_penalty_factor = 0.1`。
   - **贝叶斯加权综合信用分**（防 1 单满分霸榜）：
     $$\text{CreditScore}_p = \frac{C \cdot m + \sum_{i} w_i \cdot r_i}{C + \sum_{i} w_i}$$
     其中先验均值 $m = 4.2$，平滑常数 $C = 3.0$，$w_i = \text{base\_weight}_i \times \text{risk\_penalty\_factor}_i$，$r_i \in [1, 5]$。
4. **10% 自动随机抽检触发器**：
   - 当订单流转至 `COMPLETED` 时，云函数执行 `if (Math.random() < 0.1)`，自动写入 `audit_sampling_queue`；若运营抽检回访发现虚假刷单，后台一键标记 `flagged_fake`，触发云函数将该单评价 `risk_penalty_factor` 归零并扣除摄影师信用分。

---

### 模块 5：B 端社团阶梯套餐与多校 SaaS 管理后台 (`admin-ops`)

#### 对应申报书要求
- B 端学生组织刚需切入（基础会议记录 200 元、大型晚会 800 元等阶梯套餐）、校园调解员仲裁、未来第二年“校园合伙人 + SaaS”多校复制。

#### 逐点实现方式
1. **B 端社团跟拍专属通道**：
   - 社团负责人通过身份标记 `club_admin` 后，可在需求大厅一键选择预设“阶梯式跟拍套餐”（自动填充建议预算、拍摄时长、交付张数规范），系统优先按“按时到场率（60.6%核心诉求）+ 同类活动作品数（57.6%核心诉求）”推荐已承接过活动跟拍的摄影师。
2. **多租户权限中间件（RBAC + `school_id`）**：
   - 所有 `admin-ops` 云函数入口统一校验调用者 `roles` 与 `school_id`：
     - `partner_admin`（单校合伙人）：仅能查询和操作 `doc.school_id === caller.school_id` 的双证审核、作品审核与抽检工单。
     - `campus_mediator`（校园调解员）：在 `disputes` 仲裁页可只读拉取完整证据链（双向订单卡参数、电子协议签署ID、`delivery_evidences` 哈希与时间戳、聊天截图），录入仲裁结果。
     - `super_admin`（总部）：支持跨校数据看板与跨校 B 端商单调度。

---

### 模块 6：软著交付规范与工程质量保障

#### 对应申报书要求
- 预期研究成果第 2 项：可运行的小程序 Demo/原型 1 个；
- 预期研究成果第 6 项：**申请计算机软件著作权 1 项（平台小程序）**。

#### 软著与工程开发同步要点
- **从第一天保持干净的代码风格**：严禁复制大段第三方无关模板代码；业务代码、页面注释、云函数命名均以“南焦光年校园摄影师数字档案与信用撮合小程序”命名统一。
- **代码量要求**：核心自研前端（`.ts/.wxml/.wxss`）+ 云函数（`.js/.ts`）有效代码建议积累至 **3000 行以上**（软著登记需提交连续前 30 页 + 后 30 页源码，每页不少于 50 行，共计约 3000 行即可完整覆盖）。
- **设计说明书同步沉淀**：每个模块开发完成后，顺手在 `docs/` 下保留核心界面截图与功能操作说明，结题与软著申请时直接汇编，避免返工。

---

## 6. 全周期开发里程碑（2026.12 — 2027.12）

| 阶段 | 时间窗口 | 核心技术目标 | 验收标准（Definition of Done） |
| :--- | :--- | :--- | :--- |
| **Phase 0：答辩与原型对齐** | 2026年12月初 | 确定核心页面原型与技术架构图，完成学院答辩 | 1. 1.5分钟技术答辩稿定稿<br>2. 核心 5 页高保真原型/静态 Demo（档案库、筛选、档期、订单卡、存证页）交付给何昇龙和周林枫 |
| **Phase 1：MVP 开发与内测** | 2027年1月—3月 | 跑通全核心闭环并完成微信审核上线 | 1. 完成 L3 双证审核（含阅后即焚）+ L2 OCR<br>2. 上线数字档案库、自主档期、标签匹配<br>3. 上线双向订单卡、SHA-256 存证、1.0/0.3 评价与 10% 抽检<br>4. 邀请首批 10~20 名种子摄影师完成内测压测 |
| **Phase 2：毕业季实战与调优** | 2027年4月—6月 | 支撑“最美毕业照”C端高峰，迭代体验 | 1. 支撑 60+ 认证摄影师与 C 端批量约拍，零宕机、图床流量不超预算<br>2. 上线“毕业转青年摄影师”身份迁移与会员置顶体验 |
| **Phase 3：暑期沉淀与软著申报** | 2027年7月—8月 | 复盘优化、补齐 B 端套餐与软著材料 | 1. 完善 B 端迎新/军训阶梯跟拍套餐模板<br>2. 提交计算机软件著作权申请（源码+说明书）<br>3. 视情况探索 AI 多模态以图搜风格原型 |
| **Phase 4：迎新季与年度结题** | 2027年9月—12月 | 支撑 B 端社团拉新、沉淀年度数据结题 | 1. 累计支撑 ≥120 单真实撮合数据沉淀<br>2. 输出系统运行报告、技术结题附件与赛事技术支撑材料 |

---

## 7. 标准化工业级 Git 开发与版本管理规范

> Git 是单人全栈与 AI 辅助编程的“安全网”。高频 AI 生成代码时，规范的版本控制能保证每一次改动都**可审查、可追溯、可一键回滚**，同时直接服务于大创过程文档与软著代码归档。

### 7.1 分支模型：Trunk-Based 主干开发 + 短周期特性分支

保持 `main` 分支**永远处于可编译、可演示、可提审状态**，所有开发均在短生命周期分支中完成（建议 1~3 天内合入并删除分支），严禁长期滞留孤立开发分支：

```text
main (始终可部署/可提审) ──●────────●────────●────────●──▶ (v1.0.0)
                            ╲      ╱  ╲      ╱
                             ●──●─╱    ●────╱   ← 短生命周期分支（1~3天内合入并删除）
                         feat/auth-purge  fix/order-hash
```

- **分支命名规范**：`<prefix>/<scope>-<short-kebab-desc>`
  - `feat/...`：新功能开发（如 `feat/auth-dual-card-purge`、`feat/order-sha256-evidence`）
  - `fix/...`：缺陷修复（如 `fix/schedule-slot-lock`、`fix/credit-same-device-check`）
  - `refactor/...`：纯代码重构，不改变外部行为（如 `refactor/match-tfidf-scoring`）
  - `hotfix/...`：线上紧急修复（如毕业季流量突增修复 `hotfix/cdn-thumb-fallback`）
  - `docs/...` / `chore/...`：文档更新、依赖升级、工程配置（如 `docs/software-copyright-manual`、`chore/init-cloudbase-env`）
- **未完成功能控制**：严禁把半成品直接留在长期分支里；需要分批上线的功能，通过配置开关（Feature Flag，如 `ENABLE_CAS_LOGIN`、`ENABLE_CLIP_SEARCH`）合入 `main` 并默认关闭。
- **并行实验隔离**：需要同时尝试多个方案或并行运行多个 AI 编码任务时，使用 `git worktree add ../nanjiao-exp feat/xxx` 隔离目录，互不干扰。

### 7.2 原子化提交与 Conventional Commits 规范

每次提交遵循 **“实现最小薄片 → 本地/云端验证通过 → 立即提交存档点”** 的节奏，严禁攒几天代码打成一个几千行的巨型 Commit。

#### 1. Commit Message 格式
```text
<type>(<scope>): <简明扼要的祈使句描述，不超过50字符>

<可选正文：解释“为什么这样改（Why）”，而非重复代码里显而易见的“改了什么”>

<可选脚注：BREAKING CHANGE: <不兼容变更说明> 或 Refs: #<issue/需求编号>>
```

- **允许的 `<type>`**：
  - `feat`：新增业务功能
  - `fix`：修复 Bug
  - `refactor`：既非新功能也非修 Bug 的重构
  - `perf`：性能优化（如图片压缩、索引优化）
  - `test`：补充或修改单元测试/集成测试
  - `docs`：仅文档变更（README、ANTIGRAVITY、API/软著文档）
  - `style`：仅代码格式/缩进/分号调整（严禁夹带逻辑修改）
  - `chore`：构建脚本、依赖包、云环境配置调整
  - `revert`：回滚历史提交
- **本项目标准 `<scope>` 词典**：
  - `auth`（三级认证与阅后即焚）、`portfolio`（数字档案与水印）、`schedule`（自主档期）、`match`（风格标签与AI匹配）、`order`（双向订单卡与存证）、`credit`（加权评分与反作弊）、`admin`（多校后台与调解）、`schema`（数据库与安全规则）、`miniprogram`（全局前端）、`cloud`（公共云函数）、`docs`（文档）
- **正反例对比**：
  ```text
  # ✅ 规范示例（讲清意图与模块）
  feat(auth): enforce temp verify image deletion after manual approval

  Ensures PIPL "verify-without-storage" compliance by invoking cloud.deleteFile
  in the same workflow right after computing salted identity_hash.

  # ❌ 禁止示例
  update files / fix bug / 写了点代码 / 1129提交
  ```

#### 2. 原子性与变更体量纪律
- **关注点严格分离**：代码格式化（`style`）、结构重构（`refactor`）与新功能（`feat`）**必须分开发起独立 Commit**，禁止混在同一笔提交中。
- **控制单次提交体量**：理想单次提交/PR 约 **100 ~ 300 行**；超过 **1000 行** 的改动必须按“Schema → 云函数逻辑 → 前端页面 → 测试”拆分为多个连续原子提交。

### 7.3 提交前安全门禁与防泄密规范（Pre-Commit Hygiene）

小程序与云开发项目最容易误提交密钥与隐私文件，**每次 `git commit` 前必须完成以下 4 项检查**：

```bash
# 1. 核对即将提交的精准改动（禁止无脑 git add .）
git status
git diff --staged

# 2. 扫描暂存区是否误夹带密钥、Token、盐值或 AppSecret（有输出必须人工核查）
git diff --staged -i -G'secret|appsecret|api_key|token|password|env_salt|private_key' --name-only

# 3. 静态类型检查与代码规范检查（初始化工程后启用）
npx tsc --noEmit
npm run lint

# 4. 执行对应模块的单元测试
npm test
```

#### 本项目必配 `.gitignore` 基线（初始化仓库第一件事）
```gitignore
# 依赖与构建产物
node_modules/
cloudfunctions/*/node_modules/
miniprogram/miniprogram_npm/
dist/

# 敏感配置与密钥（严禁入库！）
.env
.env.*
*.pem
*.key
config/secrets.*

# 微信开发者工具本地私有配置（防泄露本地路径与个人调试设置）
project.private.config.json

# 临时测试素材（防误传真实学生证/校园卡测试图）
tmp-verify/
*.tmp
.DS_Store
Thumbs.db
```

> **自动化门禁建议**：初始化 Node 工程后，配置 `husky` + `lint-staged` + `commitlint`，在 `pre-commit` 自动运行 `eslint --fix` / `prettier`，在 `commit-msg` 自动校验 Conventional Commits 格式。

### 7.4 合并审查与禁止操作红线

1. **禁止高危操作**：
   - 严禁在 `main` 或任何已推送的协作分支上执行 `git push --force` / `git reset --hard` 改写公共历史；
   - 严禁未经核查执行 `git add -A` / `git add .` 将未知临时文件打包入库。
2. **合入 `main` 前自检摘要（即使单人开发也要养成工业习惯）**：
   - 采用清晰合并方式（推荐保持原子提交历史的 Fast-Forward / Merge Commit，或在杂乱实验分支合入前交互整理为干净的逻辑提交）；
   - 合并说明记录三要素：**做了什么变更（Changes）**、**刻意没动什么（Not Touched，防止范围蔓延）**、**如何验证通过（Verification）**。
3. **故障定位工具**：发现回归 Bug 时，优先使用 `git bisect` 二分定位引入问题的精确提交，并用 `git revert <hash>` 安全回滚而非粗暴强推。

### 7.5 语义化版本（SemVer）、Git Tag 与 `CHANGELOG.md`

使用 `vMAJOR.MINOR.PATCH` 语义化版本号，**以 Git Annotated Tag 作为版本唯一真相来源**，与大创里程碑和微信小程序提审版本严格一一对应：

| 版本号规则 | 含义 | 本项目对应里程碑示例 |
| :--- | :--- | :--- |
| `0.x.y` | 初期原型与内测阶段（接口与表结构仍可调整） | `v0.1.0`（答辩演示原型）、`v0.9.0`（种子摄影师内测版） |
| `MAJOR` (`vX.0.0`) | 不兼容架构升级或正式大版本里程碑 | `v1.0.0`（2027.3 MVP 正式上线）、`v2.0.0`（多校合伙人 SaaS 版） |
| `MINOR` (`v1.X.0`) | 向下兼容的新功能模块上线 | `v1.1.0`（毕业季+校友迁移）、`v1.2.0`（B端社团套餐+软著归档版） |
| `PATCH` (`v1.0.X`) | 向下兼容的 Bug 修复或安全补丁 | `v1.0.1`（修复同设备指纹兼容问题） |

- **发布打标命令**：
  ```bash
  git checkout main && git pull --ff-only
  git tag -a v1.0.0 -m "Release v1.0.0: SCNU MVP launch (auth, portfolio, tag match, order trust)"
  git push origin v1.0.0
  ```
- **维护人可读的 `CHANGELOG.md`**：每个发布版本按 `Added / Changed / Fixed / Security` 分类记录**用户可感知的影响**（不要直接把 `git log` 复制粘进去），同时可直接作为大创中期检查与结题的迭代演进证明。

---

## 8. 给 AI 编程助手（Antigravity）的默认协作规则

后续在本项目中让 Antigravity 编写或修改代码时，请遵循以下规则：
1. **先读 Schema 再写代码**：新增任何云函数或页面前，先核对本文件第 4 节集合字段，禁止随意发明与表结构冲突的字段名。
2. **安全规则检查清单**：每次编写涉及用户数据或文件的云函数时，必须显式检查：① 是否从 `cloud.getWXContext().OPENID` 获取真实身份（绝不信任前端传入的 `openid`）；② 是否校验了 `school_id`；③ 涉及证件图片的流程是否包含 `deleteFile` 清理逻辑。
3. **增量可验证交付**：按“数据库集合初始化脚本 → 云函数单元测试 → 前端页面联调”顺序分模块推进，优先完成 **Phase 1 MVP 闭环**，切忌在 MVP 完成前过度开发复杂 BI 大屏或重型分布式微服务。
4. **严格遵守第 7 节 Git 规范**：所有代码变更必须在短生命周期特性分支上按原子提交粒度推进，严格套用 `Conventional Commits` 格式与本项目 `<scope>` 词典；提交前必须核查 `git diff --staged` 防泄密（严禁提交密钥、`project.private.config.json` 或测试证件原图），并在每次变更后输出结构化修改摘要（改了什么 / 未动什么 / 如何验证）。
