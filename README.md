# customer-service-agent-pratice
梦想成为Agent开发的第一步，客服Agent练习# 客服 Agent —— 技术栈与项目计划

> 依据冻结计划 4.2–4.4 节整理（计划本身未改动），合并外部 AI 草稿中的目录结构与踩坑点，
> 并按你的实际情况修正：包管理用 uv（不用 requirements.txt），模型沿用中转站 `deepseek-v4.1-flash`。
> 当前进度：Step 1 进行中（`tools.py`）。

***

## 一、技术栈

| 层        | 选型                                                | 说明                                       |
| -------- | ------------------------------------------------- | ---------------------------------------- |
| 语言 / 包管理 | Python + uv                                       | 沿用项目一；`uv.lock` 提交仓库，锁定版本                |
| 后端       | FastAPI + uvicorn                                 | 沿用项目一的接口模式                               |
| Agent 框架 | LangChain + LangGraph                             | LangChain 管组件（Prompt、工具），LangGraph 管流程状态 |
| 工具调用     | Function Calling（OpenAI 兼容接口）                     | 模型输出结构化参数，代码执行真实动作                       |
| 模型       | 中转站 `deepseek-v4.1-flash`（`https://4sapi.org/v1`） | OpenAI 兼容；**先用下文探针验证是否支持 tool calling**  |
| 业务数据     | SQLite（标准库）                                       | 模拟订单/商品表，零依赖                             |
| 记忆       | 先内存 dict，SQLite 落盘                                | Redis 为可选升级，不必一上来引入                      |
| 人机协同     | 转人工接口 + 状态流转                                      | robot / human / ended 三态                 |
| 前端       | 复用项目一聊天页                                          | Step 6 加"转人工"按钮                          |

***

## 二、目录结构

```
customer-service-agent/
├── tools.py        # Step 1：查订单 / 查库存（进行中）
├── agent.py        # Step 2-4：Agent 主循环（先手写 ReAct，Step 3 再换 LangChain/LangGraph）
├── app.py          # FastAPI 入口（复用项目一模式）
├── static/         # 复用项目一聊天页（Step 6 加转人工按钮）
├── data/           # SQLite 文件（如落盘）
├── tests/          # Step 7：20 条测试用例
├── pyproject.toml  # uv 管理依赖
├── uv.lock
└── README.md       # 按作品集框架填写
```

***

## 三、分步计划（每步独立验收，不跳步）

### Step 1 —— 业务数据与工具

- SQLite 建订单表、商品表（字段覆盖常见查询：订单号、商品、状态、运单号、库存、价格）
- 封装纯 Python 函数：`query_order(order_id)`、`query_stock(product_name)`，查不到要有兜底文案
- ✅ 验收：`uv run tools.py` 直接调函数返回真实数据，与 LLM 无关，先保证这层是对的

### Step 2 —— 手写 Function Calling（不许跳过，直接上 LangChain 后面追问答不上来）

- 定义工具 JSON Schema（name、description、parameters）
- 调模型 API 传 `tools` 参数，解析返回的 `tool_calls`，拿参数执行真实函数
- 把函数结果作为 tool 消息回传，再让模型生成最终回答
- ✅ 验收："我的订单到哪了" → 正确调用 `query_order`，且回答中的数据来自真实函数返回

### Step 3 —— 引入 LangChain

- 用 `bind_tools` 替代手写 JSON Schema，用 LCEL 链组合 Prompt + 工具 + 模型
- ✅ 验收：Step 2 的效果用 LangChain 重实现一遍，对比代码结构差异（体会框架省了什么）

### Step 4 —— LangGraph 编排

- 用 `StateGraph` 构建状态图：意图识别 → 工具调用 → 回答 / 转人工
- 节点设计：`router`（是否需要工具）→ `tool_executor` → `responder`
- ✅ 验收：多轮对话中能连续调用多个工具（如先查订单再查库存）

### Step 5 —— 会话记忆

- 内存 dict 按 session\_id 存短期历史；超长上下文调模型做摘要压缩
- ✅ 验收：隔 10 轮仍记得订单号

### Step 6 —— 人机协同

- 会话加 `status` 字段：robot / human / ended；转人工后机器人停止回复
- ✅ 验收：人工可接管同一会话，状态流转正确

### Step 7 —— 效果评估

- 20 条预置问题，统计工具调用正确率，记录失败原因，迭代一轮
- ✅ 验收：正确率 ≥ 80%（如实记录），有缺陷清单

***

## 四、易踩坑点（提前知道）

1. **先验证中转站是否支持 tool calling**（第三方中转站不一定全支持）。探针脚本：

   ```python
   import os
   from openai import OpenAI
   client = OpenAI(base_url="https://4sapi.org/v1", api_key=os.getenv("DEEPSEEK_API"))
   resp = client.chat.completions.create(
       model="deepseek-v4.1-flash",
       messages=[{"role": "user", "content": "查一下订单 ORD20261001"}],
       tools=[{"type": "function", "function": {
           "name": "query_order",
           "description": "根据订单号查询订单状态",
           "parameters": {"type": "object",
                          "properties": {"order_id": {"type": "string"}},
                          "required": ["order_id"]}}}],
   )
   print(resp.choices[0].message.tool_calls)  # 有输出=支持；None=不支持
   ```

   若不支持，降级方案：JSON mode + prompt 约束模型输出固定格式，自己解析——这个降级方案本身是面试高频题。
2. **版本锁定**：LangChain/LangGraph 迭代快，`uv.lock` 提交仓库；网上教程可能基于旧版 API（`bind_tools`、`StateGraph` 写法有差异），照抄报错先查版本。
3. **工具健壮性尽早加**：调用失败重试、参数错误处理、最大轮数防死循环——这是"Demo 能跑"和"工程选手"的分水岭，别放最后补。
4. **答案必须基于工具真实返回**：prompt 里约束"没查到就如实说"，不许模型编造订单状态。这是交付标准，也是面试扣分点。
5. **`create_react_agent`** **可快速起步，但面试手写考的是手动** **`StateGraph`**：两者都要会，先手写再用封装。

***

## 五、交付物与简历写法（计划 4.4 原文）

- 客服 Agent 系统（业务数据 + Agent 后端 + 简易工作台 + README），GitHub 托管并附演示录屏
- 回答基于真实工具返回数据；支持多轮记忆与连续工具调用；支持机器人 → 人工接管
- 简历写法："基于 LangChain + LangGraph 开发客服 Agent，通过 Function Calling 实现订单/库存查询等工具调用，支持多轮记忆与机器人转人工接管；独立设计业务数据表与 20 条测试用例，工具调用正确率 ≥ 80%。"


