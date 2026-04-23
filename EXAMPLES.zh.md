# 示例（中文带注释版）

> 📖 本文档是 [`EXAMPLES.md`](./EXAMPLES.md) 的中文版，用真实代码对比展示四条原则。
> 每个示例都展示：**LLM 常犯的错** vs **应该怎么做**。
>
> ⚠️ **翻译版本说明**：基于上游 commit `2c60614`。原文有更新时**以英文版为准**，本文可能滞后。

---

## 1. 编码前思考

### 示例 1：隐藏的假设

**用户请求：** "添加一个导出用户数据的功能"

**❌ LLM 常见做法（错误假设）**

```python
def export_users(format='json'):
    """导出所有用户到文件。"""
    users = User.query.all()

    if format == 'json':
        with open('users.json', 'w') as f:
            json.dump([u.to_dict() for u in users], f)
    elif format == 'csv':
        with open('users.csv', 'w') as f:
            writer = csv.DictWriter(f, fieldnames=['id', 'email', 'name'])
            writer.writeheader()
            writer.writerows([u.to_dict() for u in users])

    return f"Exported {len(users)} users"
```

**问题：**
- 假设要导出**所有**用户（分页呢？隐私呢？）
- 假设了文件位置，没问
- 假设了要包含哪些字段
- 假设 CSV 字段，没核对实际数据结构

> 💡 **新手提示**：上面这段代码本身没语法错误，但它建立在 4 个未确认的假设上。如果用户实际想要的是"管理后台点一下下载到浏览器"，这段代码全部白写。

**✅ 应该这样做（呈现假设）**

```
实现之前，我需要确认几点：

1. **范围**：导出全部用户还是筛选后的子集？（涉及隐私）
2. **形式**：你说"导出"，是指：
   - 浏览器下载文件？
   - 后台任务+邮件通知？
   - 返回数据的 API 接口？
3. **字段**：包含哪些用户字段？（有些可能敏感）
4. **数据量**：通常多少用户？（影响实现方式）

最简方案：加一个返回分页 JSON 的 API 接口。
如果要文件导出，需要更多信息。

你倾向哪种？
```

---

### 示例 2：多种解释

**用户请求：** "让搜索更快"

**❌ LLM 常见做法（默默选一种）**

```python
# 加缓存、加数据库索引、加异步处理
# 没有问"哪种'更快'重要"
@lru_cache(maxsize=1000)
async def search(query: str) -> List[Result]:
    # ... 200 行优化代码
```

> 💡 **新手提示**：「更快」这个词模糊到几乎没意义。响应快？吞吐量大？感官上快？三种"更快"的实现完全不同。

**✅ 应该这样做**

```
"让搜索更快" 可能意味着：

1. **响应时间更快**（500ms → <100ms）
   - 加数据库索引
   - 缓存高频查询
   - 预估工作量：2 小时

2. **承载更多并发搜索**（吞吐量）
   - 加 async/await
   - 连接池
   - 预估工作量：4 小时

3. **感官上更快**（用户体验）
   - 立即显示部分结果
   - 渐进式加载
   - 预估工作量：3 小时

当前搜索一般 ~500ms 完成。
你的场景哪个最重要？
```

---

## 2. 简洁优先

### 示例 1：过度抽象

**用户请求：** "加一个计算折扣的函数"

**❌ LLM 常见做法（过度工程）**

```python
from abc import ABC, abstractmethod
from enum import Enum
from typing import Protocol, Union
from dataclasses import dataclass

class DiscountStrategy(ABC):
    @abstractmethod
    def calculate(self, amount: float) -> float:
        pass

class PercentageDiscount(DiscountStrategy):
    def __init__(self, percentage: float):
        self.percentage = percentage

    def calculate(self, amount: float) -> float:
        return amount * (self.percentage / 100)

class FixedDiscount(DiscountStrategy):
    def __init__(self, fixed_amount: float):
        self.fixed_amount = fixed_amount

    def calculate(self, amount: float) -> float:
        return min(self.fixed_amount, amount)

@dataclass
class DiscountConfig:
    strategy: DiscountStrategy
    min_purchase: float = 0.0
    max_discount: float = float('inf')

class DiscountCalculator:
    def __init__(self, config: DiscountConfig):
        self.config = config

    def apply_discount(self, amount: float) -> float:
        if amount < self.config.min_purchase:
            return 0
        discount = self.config.strategy.calculate(amount)
        return min(discount, self.config.max_discount)

# 用一次需要 30+ 行的初始化代码
```

> 💡 **新手提示**：这段代码用了"策略模式"——经典设计模式。问题不是模式本身，而是**用户只问了一个简单计算**，根本不需要这套架构。设计模式是用来解决复杂度的，没有复杂度时强用反而制造复杂度。

**✅ 应该这样做（简单）**

```python
def calculate_discount(amount: float, percent: float) -> float:
    """计算折扣金额。percent 应为 0-100。"""
    return amount * (percent / 100)

# 用法
discount = calculate_discount(100.0, 10.0)  # 打 10% 折扣
```

**何时再加复杂度：** 只有当真的需要多种折扣类型时才加。这个需求以后才出现，到时再重构。

---

### 示例 2：投机性功能

**用户请求：** "把用户偏好保存到数据库"

**❌ LLM 常见做法（多余功能）**

```python
class PreferenceManager:
    def __init__(self, db, cache=None, validator=None):
        self.db = db
        self.cache = cache or InMemoryCache()
        self.validator = validator or DefaultValidator()

    def save(self, user_id: int, prefs: dict,
             merge: bool = True,
             validate: bool = True,
             notify: bool = False) -> bool:
        """保存偏好，可选合并、校验、通知。"""

        if validate:
            errors = self.validator.validate(prefs)
            if errors:
                raise ValidationError(errors)

        existing = self.get(user_id) if merge else {}

        if merge:
            existing.update(prefs)
            prefs = existing

        self.db.execute(
            "UPDATE users SET preferences = ? WHERE id = ?",
            (json.dumps(prefs), user_id)
        )

        if self.cache:
            self.cache.set(f"prefs:{user_id}", prefs)

        if notify:
            self.notify_preference_change(user_id, prefs)

        return True

    def notify_preference_change(self, user_id: int, prefs: dict):
        # 又是 30 行没人要的功能
        pass
```

**✅ 应该这样做（只做被要求的）**

```python
def save_preferences(db, user_id: int, preferences: dict):
    """保存用户偏好到数据库。"""
    db.execute(
        "UPDATE users SET preferences = ? WHERE id = ?",
        (json.dumps(preferences), user_id)
    )
```

**以后真有需要再加：** 缓存（性能成问题时）、校验（出现脏数据时）、合并（需求出现时）。

> 💡 **新手提示**：不是说缓存/校验/通知不好，而是**还没遇到这些需求时不要预先加**。预先加了你还得维护、测试、读懂这些代码——而它们可能永远不会被用到。

---

## 3. 外科手术式修改

### 示例 1：顺手重构

**用户请求：** "修复空 email 导致校验器崩溃的 bug"

**❌ LLM 常见做法（改太多）**

```diff
  def validate_user(user_data):
-     # Check email format
-     if not user_data.get('email'):
+     """Validate user data."""
+     email = user_data.get('email', '').strip()
+
+     # Validate email
+     if not email:
          raise ValueError("Email required")
-
-     # Basic email validation
-     if '@' not in user_data['email']:
+     if '@' not in email or '.' not in email.split('@')[1]:
          raise ValueError("Invalid email")

-     # Check username
-     if not user_data.get('username'):
+     # Validate username
+     username = user_data.get('username', '').strip()
+     if not username:
          raise ValueError("Username required")
+     if len(username) < 3:
+         raise ValueError("Username too short")
+     if not username.isalnum():
+         raise ValueError("Username must be alphanumeric")

      return True
```

**问题：**
- 把 email 校验逻辑也"改进"了（超出 bug 修复范围）
- 加了没人要的 username 校验
- 改了注释
- 加了 docstring

> 💡 **新手提示**：这个 diff 看起来"高质量"，但如果你是 reviewer：你怎么知道哪些改动是修 bug 的，哪些是顺手改的？万一"顺手改的" username 校验导致老用户登不上，你还得回头排查这个无关改动。

**✅ 应该这样做（外科手术）**

```diff
  def validate_user(user_data):
      # Check email format
-     if not user_data.get('email'):
+     email = user_data.get('email', '')
+     if not email or not email.strip():
          raise ValueError("Email required")

      # Basic email validation
-     if '@' not in user_data['email']:
+     if '@' not in email:
          raise ValueError("Invalid email")

      # Check username
      if not user_data.get('username'):
          raise ValueError("Username required")

      return True
```

**只改了：** 修复空 email 处理的几行。

---

### 示例 2：风格漂移

**用户请求：** "给 upload 函数加日志"

**❌ LLM 常见做法（重新格式化）**

```diff
- def upload_file(file_path, destination):
+ def upload_file(file_path: str, destination: str) -> bool:
+     """Upload file to destination with logging."""
+     logger.info(f"Uploading {file_path} to {destination}")
+
      try:
-         with open(file_path, 'rb') as f:
-             data = f.read()
-
-         response = requests.post(destination, files={'file': data})
-
-         if response.status_code == 200:
-             return True
-         else:
-             return False
+         with open(file_path, "rb") as f:
+             data = f.read()
+         response = requests.post(destination, files={"file": data})
+         success = response.status_code == 200
+
+         if success:
+             logger.info(f"Upload successful: {file_path}")
+         else:
+             logger.error(f"Upload failed: {file_path}, status={response.status_code}")
+
+         return success
      except Exception as e:
-         print(f"Error: {e}")
+         logger.exception(f"Upload error for {file_path}: {e}")
          return False
```

**问题：**
- 把单引号 `'` 改成了双引号 `"`
- 加了没人要的类型注解
- 加了 docstring
- 改了空白格式
- 改了布尔返回逻辑

**✅ 应该这样做（匹配现有风格）**

```diff
+ import logging
+
+ logger = logging.getLogger(__name__)
+
  def upload_file(file_path, destination):
+     logger.info(f'Starting upload: {file_path}')
      try:
          with open(file_path, 'rb') as f:
              data = f.read()

          response = requests.post(destination, files={'file': data})

          if response.status_code == 200:
+             logger.info(f'Upload successful: {file_path}')
              return True
          else:
+             logger.error(f'Upload failed: {file_path}, status={response.status_code}')
              return False
      except Exception as e:
-         print(f"Error: {e}")
+         logger.exception(f'Upload error: {file_path}')
          return False
```

**保持了：** 单引号、无类型注解、原布尔逻辑、原空白风格。

> 💡 **新手提示**：如果你的项目已经统一用单引号，新代码也要用单引号——即使你（或 LLM）觉得双引号更好。代码风格的"对错"远不如**一致性**重要。

---

## 4. 目标驱动执行

### 示例 1：模糊 vs 可验证

**用户请求：** "修复认证系统"

**❌ LLM 常见做法（模糊方案）**

```
我会按以下步骤修复认证系统：
1. 检查代码
2. 找出问题
3. 进行改进
4. 测试改动

[然后没有清晰成功标准就开始改]
```

> 💡 **新手提示**：上面这种"步骤"看起来合理，但全是动词没有标准——"找出问题"找完算什么？"测试改动"测什么？这种计划等于没有计划。

**✅ 应该这样做（可验证目标）**

```
要"修复认证"，需要先定义成功标准。
具体是什么问题？

如果问题是"用户改完密码后老 session 还能用"：

计划：
1. 写测试：改密码 → 验证旧 session 失效
   验证：测试失败（成功复现 bug）

2. 实现：改密码时使旧 session 失效
   验证：测试通过

3. 检查边界情况：多端登录、并发改密码
   验证：补充测试通过

4. 验证无回归：现有 auth 测试仍通过
   验证：完整测试套件全绿

当前 auth 模块测试覆盖率：[显示覆盖率]
你看到的具体认证问题是什么？
```

---

### 示例 2：多步任务+验证

**用户请求：** "给 API 加限流"

**❌ LLM 常见做法（一次做完）**

```python
# 一个 commit 实现完整限流：Redis + 多策略 + 配置系统 + 监控
# 300 行代码，没有清晰的验证步骤
```

**✅ 应该这样做（增量+验证）**

```
限流计划：

1. 加内存版基础限流（单接口）
   验证：
   - 测试：100 次请求 → 前 10 次成功，后续返回 429
   - 手动：curl 调用 11 次，看到限流报错

2. 抽成中间件（应用到所有接口）
   验证：
   - 测试：限流应用到 /users 和 /posts
   - 现有接口测试仍通过

3. 加 Redis 后端（多机部署）
   验证：
   - 测试：限流计数在重启后持久
   - 测试：两个实例共享限流计数器

4. 加配置（每接口不同限流）
   验证：
   - 测试：/search 允许 10/分钟，/users 允许 100/分钟
   - 配置文件正确解析

每一步独立可验证、可部署。
从第 1 步开始？
```

> 💡 **新手提示**：把大任务切成"每步可验证"的小步，好处是：
> 1. 任何一步失败你都能马上发现，不会累积错误
> 2. 任何一步都可以单独上线，不必等全部完成
> 3. 出问题时容易定位（只需查最后一步改了什么）

---

### 示例 3：测试优先验证

**用户请求：** "排序在分数重复时会出错"

**❌ LLM 常见做法（不复现就改）**

```python
# 没确认 bug 就直接改排序逻辑
def sort_scores(scores):
    return sorted(scores, key=lambda x: (-x['score'], x['name']))
```

> 💡 **新手提示**：这个"修复"可能是对的，也可能没对——因为你根本没看到 bug 在哪里发生。万一真正的 bug 是"排序根本没被调用"，这个改动毫无意义。

**✅ 应该这样做（先复现）**

```python
# 1. 先写一个能复现问题的测试
def test_sort_with_duplicate_scores():
    """测试多个项目分数相同时的排序。"""
    scores = [
        {'name': 'Alice', 'score': 100},
        {'name': 'Bob', 'score': 100},
        {'name': 'Charlie', 'score': 90},
    ]

    result = sort_scores(scores)

    # bug 表现：相同分数时顺序不稳定
    # 反复跑这个测试，应该得到一致结果
    assert result[0]['score'] == 100
    assert result[1]['score'] == 100
    assert result[2]['score'] == 90

# 验证：跑 10 次测试 → 因顺序不一致而失败

# 2. 用稳定排序修复
def sort_scores(scores):
    """按分数降序，相同分数按名字升序排。"""
    return sorted(scores, key=lambda x: (-x['score'], x['name']))

# 验证：测试稳定通过
```

> 💡 **新手提示：测试优先（TDD）的精髓**
> 1. 先写一个**能复现 bug** 的测试（应该失败）
> 2. 再改代码让测试通过
> 3. 这样你就有了**机器可验证**的证据：bug 真的存在过、bug 真的被修了
> 还有个隐形好处：未来有人不小心把这个 bug 引入回来，测试会立刻失败。

---

## 反模式总结

| 原则 | 反模式 | 解法 |
|-----|-------|-----|
| 编码前思考 | 默默假定文件格式、字段、范围 | 显式列出假设，请求澄清 |
| 简洁优先 | 给单一折扣计算上策略模式 | 一个函数搞定，复杂度真出现时再加 |
| 外科手术修改 | 修 bug 时顺手改引号、加类型注解 | 只改解决问题的那几行 |
| 目标驱动 | "我会检查并改进代码" | "为 bug X 写测试 → 让它通过 → 验证无回归" |

---

## 核心洞察

那些"过度复杂"的示例并非**明显错误**——它们都是教科书上的设计模式和"最佳实践"。问题在于**时机**：在还不需要时就引入复杂度，导致：

- 代码更难理解
- 引入更多 bug
- 实现更慢
- 更难测试

而"简单"的版本：
- 易于理解
- 实现更快
- 易于测试
- **真有需要时再重构成复杂版本**

> 💡 **新手提示：复杂度的真正成本**
> 很多新人觉得"用了设计模式 = 代码更专业"。其实复杂度本身是有成本的——后人读代码、debug、改需求时都要付出。
> 一个原则：**复杂度应该被需求拉出来，不是被想象推出来。**

---

## 一句话总结

> **好代码是把今天的问题简单解决的代码，不是过早解决明天问题的代码。**

---

## 延伸阅读

- [`CLAUDE.zh.md`](./CLAUDE.zh.md) — 四条原则的中文解读
- [`GUIDE.zh.md`](./GUIDE.zh.md) — 怎么用这个项目
- [`EXAMPLES.md`](./EXAMPLES.md) — 英文原版
