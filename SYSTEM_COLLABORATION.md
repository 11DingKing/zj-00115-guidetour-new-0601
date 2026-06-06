# 研学讲座排班系统 - 核心协同逻辑说明

## 一、讲解员资质建模

讲解员的资质通过 **三张表关联 + 维度字段** 的方式建模，形成"人-主题-场地"的三维资质矩阵：

### 1.1 核心实体关系

```
Staff（讲解员）
  ├─ 基础字段：name, staff_type（讲解员/讲师）
  ├─ 能力维度：star_rating（星级，默认3.0）, total_service_hours（累计服务时长）
  ├─ 成长维度：total_points（总积分）, current_level（当前等级）, is_excellent（优秀标识）
  ├─ 关联表1：StaffTheme → 擅长主题（多对多，带熟练度）
  └─ 关联表2：StaffVenue → 可上岗场地（多对多，带持证标识）
```

### 1.2 主题擅长度（StaffTheme）[models.py:126-136]

| 字段 | 说明 |
|------|------|
| `staff_id` | 讲解员ID |
| `theme_id` | 主题ID |
| `proficiency_level` | 熟练度等级（1-5，默认3） |

**设计意图**：同一个讲解员可以擅长多个主题，熟练度用于推荐排序时加权。

### 1.3 场地上岗资格（StaffVenue）[models.py:139-149]

| 字段 | 说明 |
|------|------|
| `staff_id` | 讲解员ID |
| `venue_id` | 场地ID |
| `is_certified` | 是否持证上岗（默认True） |

**设计意图**：某些场地可能需要特殊培训或认证才能上岗，用此字段做硬校验。

### 1.4 星级与成长体系

| 字段 | 说明 | 更新时机 |
|------|------|----------|
| `star_rating` | 星级评分（1.0-5.0） | 观众提交评价后，取所有历史评价平均值 |
| `review_count` | 评价次数 | 每次评价后+1 |
| `total_service_hours` | 累计服务时长 | 每次活动完成后累加 |
| `total_points` | 累计积分 | 每次服务根据时长+评分计算 |
| `current_level` | 等级（1-N） | 积分达到阈值时自动晋升 |

---

## 二、排班校验三道防线

系统通过 **三层校验** 确保排班合法，任何一层不通过都无法完成分配：

### 2.1 第一层：资质校验（is_staff_qualified）[crud.py:172-199]

**校验逻辑**：
```python
# 1. 角色类型匹配
if role == LECTURER and staff.staff_type != LECTURER → 报错
if role == GUIDE and staff.staff_type != GUIDE → 报错

# 2. 主题擅长校验（查 StaffTheme 关联）
if not StaffTheme(staff_id, theme_id) 存在 → 报错"不擅长该主题"

# 3. 场地资格校验（查 StaffVenue 关联）
if not StaffVenue(staff_id, venue_id, is_certified=True) 存在 → 报错"不具备该场地上岗资格"
```

### 2.2 第二层：时间冲突校验（is_staff_available）[crud.py:155-169]

**核心算法**：
```python
def _check_time_overlap(start1, end1, start2, end2):
    return start1 < end2 and start2 < end1  # 两个时间段有交集
```

**校验逻辑**：
1. 查询该讲解员所有 `已排定` 和 `草稿` 状态的排班
2. 逐一检查新时间段与已有时间段是否重叠
3. 支持 `exclude_session_id` 参数（编辑场次时排除自身）

### 2.3 第三层：人员充足性校验（is_session_fully_staffed）[crud.py:236-254]

**判定规则**：
```
场次排定 = (讲解员人数 ≥ 所需讲解员数) AND (不需要讲师 OR 已有讲师)
```

**状态联动**：
- 当添加最后一名所需人员时，场次自动从 `草稿` → `已排定` [crud.py:365-366]
- 当删除人员导致不足时，场次自动从 `已排定` → `草稿` [crud.py:383-385]
- 变更时间/人数导致不足时，也自动回退到草稿 [crud.py:338-340]

### 2.4 排班校验完整流程图

```mermaid
flowchart TD
    A[发起排班请求] --> B[第一层: 资质校验]
    B -->|角色不匹配| Z[拒绝分配]
    B -->|不擅长主题| Z
    B -->|无场地资格| Z
    B -->|资质通过| C[第二层: 时间冲突校验]
    
    C -->|时间重叠| Z
    C -->|时间可用| D[第三层: 岗位配额校验]
    
    D -->|讲师已超1人| Z
    D -->|讲解员超额| E[告警但允许]
    D -->|配额正常| F[创建Assignment记录]
    
    F --> G[检查人员是否充足]
    G -->|已充足且是草稿| H[自动标记为已排定]
    G -->|不充足| I[保持草稿状态]
    H --> J[完成分配]
    I --> J
    E --> F
```

**关键代码位置**：
- 单条排班校验：`crud.py:202-233` → `validate_assignment()`
- 创建排班：`crud.py:349-370` → `create_assignment()`
- 删除排班：`crud.py:373-388` → `delete_assignment()`

---

## 三、星级与等级滚动更新机制

### 3.1 触发入口

观众提交评价时触发完整更新链路 [crud.py:1495-1529] → `create_review()`

### 3.2 更新流程

```mermaid
flowchart TD
    A[观众提交评价] --> B[标记场次为已完成]
    B --> C[遍历场次所有讲解员]
    C --> D[累加服务时长]
    D --> E[计算服务积分]
    E --> F[更新总积分+校验等级晋升]
    F --> G[重新计算星级平均分]
    G --> H[更新星级和评价次数]
    
    E:::highlight
    F:::highlight
    G:::highlight
    classDef highlight fill:#f9f,stroke:#333,stroke-width:2px
```

### 3.3 积分计算公式 [crud.py:1169-1172]

```python
def calculate_service_points(duration_hours, rating):
    base_points = int(duration_hours * 10)      # 每小时10积分
    rating_bonus = (rating - 3) * 5             # 3星及以上有奖励，5星+10分，3星0分
    return max(0, base_points + max(0, rating_bonus))
```

**举例**：
- 2小时活动 + 5星评价 = 2*10 + (5-3)*5 = 30积分
- 2小时活动 + 3星评价 = 2*10 + 0 = 20积分
- 2小时活动 + 2星评价 = 2*10 + 0 = 20积分（差评不扣分）

### 3.4 星级更新数据流图

```mermaid
flowchart LR
    subgraph 输入层
        A[评价数据]:::input
        B[场次数据]:::input
    end
    
    subgraph 计算层
        C[时长计算<br/>end-start]:::calc
        D[积分计算<br/>时长*10 + 评分奖励]:::calc
        E[平均分计算<br/>Σrating/评价次数]:::calc
    end
    
    subgraph 状态更新层
        F[累加服务时长<br/>total_service_hours]:::update
        G[累加积分+校验晋升<br/>total_points, current_level]:::update
        H[更新星级<br/>star_rating, review_count]:::update
        I[生成积分记录<br/>PointRecord]:::update
        J[授予新勋章<br/>StaffBadge]:::update
    end
    
    subgraph 输出层
        K[Staff表更新]
        L[成长轨迹可追溯]
    end
    
    A --> C
    B --> C
    C --> D
    A --> D
    D --> G
    G --> I
    G -->|达到阈值| J
    A --> E
    E --> H
    C --> F
    
    F --> K
    G --> K
    H --> K
    I --> L
    J --> L
    
    classDef input fill:#9f9,stroke:#333
    classDef calc fill:#99f,stroke:#333
    classDef update fill:#ff9,stroke:#333
```

### 3.5 等级晋升逻辑 [crud.py:1175-1256]

1. **积分累加**：新积分 = 旧积分 + 本次获得积分
2. **匹配等级**：根据总积分在 `LevelBadge` 表中查找对应等级
3. **等级变更**：如新等级 > 旧等级，触发晋升
4. **勋章授予**：自动授予新等级勋章，旧勋章标记为历史
5. **记录追溯**：每条积分变动都生成 `PointRecord` 记录

### 3.6 月度榜单与优秀标识 [crud.py:1324-1407]

每月可执行 `settle_monthly_ranking()`：
1. 按「月度积分 → 好评率」排序
2. 前N名标记为 `is_excellent = True`，有效期2个月
3. 优秀讲解员在推荐排序时额外加5分权重

---

## 四、变更联动核对机制

当学校临时修改时间或人数时，系统通过 **冲突检测 → 建议生成 → 自动执行** 三步流程处理：

### 4.1 变更申请生命周期

```
提交申请 → 待审核 → 审核通过 → 冲突检测 → 执行变更 → 已执行
                ↓
              已拒绝
```

### 4.2 冲突检测算法（check_conflicts_and_generate_suggestions）[crud.py:685-753]

**检测两类冲突**：

| 冲突类型 | 触发条件 | 处理策略 |
|---------|---------|---------|
| TIME_OVERLAP | 变更时间后，已有排班人员在新时间段有其他安排 | 寻找替代人员 |
| STAFF_SHORTAGE | 变更人数后，所需讲解员数 > 当前已安排人数 | 推荐补充人员 |

### 4.3 重排建议生成

对每个冲突自动生成解决方案：

1. **时间冲突**：调用 `find_replacement_staff()`
   - 用 `get_recommended_staff()` 按匹配度排序
   - 过滤掉本场次已安排人员
   - 检查新时间段可用性
   - 返回最合适的替代人选

2. **人员缺口**：调用 `get_recommended_staff()`
   - 按匹配度排序推荐讲解员
   - 推荐数量 = 缺口数 × 2（提供选择余地）

**推荐评分公式** [crud.py:1453-1459]：
```
score = (星级 × 2) + (熟练度 × 0.5) + (等级 × 0.3) 
      + (可用 ? 3 : 0) + (场地持证 ? 1 : 0) + (优秀 ? 5 : 0)
```

### 4.4 变更执行流程（execute_change_request）[crud.py:769-907]

1. 更新场次的时间/人数字段
2. 遍历所有未解决冲突：
   - 时间冲突：尝试用建议的替代人员替换
   - 人员缺口：尝试用建议的补充人员补齐
3. 重新校验人员充足性
4. 不足则自动回退到草稿状态
5. 记录完整变更历史

---

## 五、人力饱和预警算法

### 5.1 主题维度缺口预警（check_staff_shortage）[crud.py:409-474]

**计算逻辑**：
```
1. 统计未来所有草稿/已排定场次，按主题汇总需求：
   - guides_needed_sum = Σ 每场所需讲解员数
   - lecturers_needed_sum = Σ 需要讲师的场次

2. 统计每个主题的可用人力：
   - available_guides = 活跃讲解员中擅长该主题的人数
   - available_lecturers = 活跃讲师中擅长该主题的人数

3. 预警阈值（可配置）：
   WARNING_STAFF_SHORTAGE_THRESHOLD = 0.3
   
4. 触发条件：
   if available_guides / guides_needed_sum < 0.3 → 生成"人员不足"预警
   if lecturers_needed_sum > 0 and available_lecturers == 0 → 生成"无可用讲师"预警
```

**配置位置**：`config.py:12`

### 5.2 个人维度饱和度统计（get_staff_saturation）[crud.py:511-552]

**饱和度公式**：
```
saturation_rate = 实际排班小时数 / 可用工作小时数 × 100%

其中：
- 可用工作小时数 = 统计天数 × 8小时/天
- 实际排班小时数 = 已排定+已完成场次的时长总和（按时间段精确切割）
```

**用途**：管理员查看每个人的工作负载，避免过度排班。

---

## 六、核心模块调用关系总览

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  场次管理   │────▶│  排班校验   │────▶│  人员管理   │
│ sessions.py │     │  crud.py    │     │  staff.py   │
└─────────────┘     └─────────────┘     └─────────────┘
        │                   │                   │
        │                   │                   ▼
        │                   │           ┌─────────────┐
        │                   │           │  成长体系   │
        │                   │           │ ranking.py  │
        │                   │           └─────────────┘
        │                   │                   ▲
        ▼                   ▼                   │
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  变更管理   │────▶│  评价管理   │────▶│  预警管理   │
│ changes.py  │     │ reviews.py  │     │ warnings.py │
└─────────────┘     └─────────────┘     └─────────────┘
```

---

## 七、关键代码速查表

| 功能 | 文件 | 函数 |
|------|------|------|
| 排班完整校验 | crud.py:202 | `validate_assignment()` |
| 时间冲突检查 | crud.py:155 | `is_staff_available()` |
| 资质校验 | crud.py:172 | `is_staff_qualified()` |
| 人员充足检查 | crud.py:236 | `is_session_fully_staffed()` |
| 创建评价+更新星级 | crud.py:1495 | `create_review()` |
| 星级重新计算 | crud.py:1475 | `update_staff_rating_and_points()` |
| 积分计算 | crud.py:1169 | `calculate_service_points()` |
| 积分累加+晋升 | crud.py:1175 | `add_points()` |
| 冲突检测+建议 | crud.py:685 | `check_conflicts_and_generate_suggestions()` |
| 执行变更+重排 | crud.py:769 | `execute_change_request()` |
| 人员缺口预警 | crud.py:409 | `check_staff_shortage()` |
| 饱和度计算 | crud.py:511 | `get_staff_saturation()` |
| 人员推荐排序 | crud.py:1420 | `get_recommended_staff()` |
| 月度榜单结算 | crud.py:1324 | `settle_monthly_ranking()` |

---

**文档生成时间**：2026-06-06
**对应代码版本**：v1.0.0
**维护说明**：修改核心校验逻辑时请同步更新本文档
