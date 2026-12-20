# A2A 实验仓库

本仓库旨在记录和演示使用 Google Agent Development Kit (ADK) 和 Agent-to-Agent (A2A) 协议进行 Agent 开发与交互的实验过程。

## 实验目的

通过实际操作，深入理解 A2A 协议的工作原理，体验 Google ADK 的开发流程，并探索将自定义大语言模型（如此次实验使用的火山 deepseek 模型，通过 LiteLLM 集成）接入 A2A 生态的可能性。

## 实验环境与步骤

### 1. 基础设置

- 克隆 Google A2A 官方仓库：`git clone https://github.com/google/A2A.git`
- 创建独立的实验目录（例如 `A2A_exp`）。
- 将官方仓库 `samples/python/agents/google_adk` 和 `samples/python/common` 目录复制到实验目录。
- 将官方仓库 `samples/python/hosts/cli` 目录复制到实验目录。
- 将官方仓库 `samples/python/hosts/multiagent/ui` 目录复制到实验目录。

### 2. Python 环境 (使用 uv)

在 `A2A_exp` 根目录下初始化并激活虚拟环境：
```bash
uv init
uv venv
.venv/Scripts/activate
```

### 3. Agent (`google_adk`) 配置与运行

- **安装依赖:**
  ```bash
  # 进入 google_adk 目录
  cd google_adk
  # 安装 ADK 和 LiteLLM
  uv pip install google-adk litellm python-dotenv # 添加 dotenv 用于加载 .env
  ```
  *注意：* 实验发现直接安装 `google-adk` 包可能无法解决 `common` 包的导入问题，因此需要将 `common` 目录手动复制到项目根目录，并在 `pyproject.toml` 中声明。

- **修改 `pyproject.toml` (在 `A2A_exp` 根目录):**
  确保 `[tool.setuptools]` 或类似部分包含 `common`, `google_adk` 等。 (如果使用 `uv init` 初始化，可能不需要手动修改，但需确保 uv 能找到这些包)

  ```toml
  [project]
  name = "a2a-exp"
  version = "0.1.0"
  description = "A2A Experimentation Repository"
  readme = "README.md"
  requires-python = ">=3.10" # 根据实际情况调整
  dependencies = [
      "google-adk",
      "litellm",
      "python-dotenv",
      # 添加 cli 和 ui 需要的其它依赖
      "jwcrypto",
      "PyJWT",
      "asyncclick",
      "fastapi",
      "httpx",
      "httpx-sse",
      "mesop",
      "pandas",
      "pydantic",
      "uvicorn",
      "ruff"
  ]

  [tool.uv.sources]
  # 如果需要，可以指定 pypi 源
  # default = "https://pypi.tuna.tsinghua.edu.cn/simple"

  # 确保 uv 能找到本地包
  # (uv 通常会自动发现同级目录，或者需要更复杂的配置)
  # 如果遇到问题，可以考虑将 common, google_adk 等作为 path dependencies 添加
  ```

- **配置 Agent 使用 LiteLLM:**
  - 修改 `google_adk/agent.py`：
    - 导入 `LiteLlm`: `from google.adk.models.lite_llm import LiteLlm`
    - 导入 `load_dotenv`: `from dotenv import load_dotenv`
    - 在脚本开始处加载环境变量: `load_dotenv()`
    - 修改 `_build_agent` 方法，将 `model` 参数指向 `LiteLlm` 实例，并指定模型名称（例如火山引擎模型）。
    ```python
    from google.adk.models.lite_llm import LiteLlm
    from dotenv import load_dotenv

    load_dotenv() # 加载 .env 文件

    # ... 其他导入 ...

    class ReimbursementAgent(Agent):
        # ... 其他方法 ...
        def _build_agent(self) -> LlmAgent:
           """Builds the LLM agent for the reimbursement agent."""
           return LlmAgent(
               model=LiteLlm(model="volcengine/ep-xxxxxxxxxxxx-xxxxx"), # 替换为你的模型 endpoint ID
               name="reimbursement_agent",
               description=(
                   "This agent handles the reimbursement process for the employees"
                   " given the amount and purpose of the reimbursement."
               ),
           )
        # ... 其他方法 ...
    ```
  - 在 `google_adk` 目录下创建 `.env` 文件并添加 API 密钥：
    ```
    VOLCENGINE_API_KEY=xxxxxxxxxxxxxxxxx
    ```
  - 将 `.env` 添加到 `.gitignore` 文件。

- **运行 Agent 服务:**
  ```bash
  # 确保在 google_adk 目录下
  uv run .
  ```
  服务将在 `http://localhost:10002` (默认) 监听。

### 4. Host (CLI) 配置与运行

- **安装依赖:** (已在步骤 3 中通过根目录的 `pyproject.toml` 安装)
  ```bash
  # 确保在项目根目录安装了 jwcrypto, PyJWT, asyncclick
  # uv pip install jwcrypto PyJWT asyncclick
  ```
- **运行 CLI Host:**
  ```bash
  # 进入 cli 目录
  cd ../cli
  # 运行并连接到 Agent 服务
  uv run . --agent http://localhost:10002
  ```
  按照提示输入与 Agent 的交互内容。

### 5. Host (Web UI) 配置与运行

- **安装依赖:** (已在步骤 3 中通过根目录的 `pyproject.toml` 安装)
  ```bash
  # 确保在项目根目录安装了 asyncio, fastapi, httpx, httpx-sse, mesop, pandas, pydantic, uvicorn, ruff
  # uv pip install asyncio fastapi httpx httpx-sse mesop pandas pydantic uvicorn ruff
  ```
- **修改代码 (如果需要):**
  - 检查并修改 `ui/service/server/adk_host_manager.py` 和 `ui/main.py` 中的导入路径，移除可能存在的 `hosts.` 前缀，确保能正确导入根目录下的 `common` 和 `google_adk`。
  - 确保 `ui/main.py` 或其调用的模块能正确加载环境变量（例如也使用 `dotenv`）。

- **配置 UI 的环境变量:**
  - 在 `ui` 目录下创建 `.env` 文件 (如果需要，例如 Google API Key 用于 Host Agent 本身的功能，但本次实验主要依赖 Remote Agent):
    ```
    GOOGLE_API_KEY=YOUR_GOOGLE_API_KEY # 如果 Host Agent 需要 Gemini
    ```

- **运行 Web UI Host:**
  ```bash
  # 进入 ui 目录
  cd ../ui
  # 运行 UI 服务
  uv run main.py
  ```
  访问 `http://localhost:12000/event_list` (或 `main.py` 中配置的地址)。

### 6. Web UI 实验

- 在 Web UI 界面中，配置 "Remote Agents" 指向运行中的 Agent 服务地址 (`http://localhost:10002`)。
- 在聊天框中输入请求，例如 "Can you reimburse me $20 for my lunch with the clients?"
- 观察交互流程：
    - Agent 识别到信息不足（缺少日期）。
    - Agent 通过 A2A 协议返回一个表单 (`form`) 给 Host。
    - Web UI Host 渲染该表单。
    - 用户在表单中补充日期信息并提交。
    - Host 将包含补充信息的表单数据发送回 Agent。
    - Agent 处理完成，返回最终确认信息。
- 可以通过 Web UI 的 "Event List" 和 "Task List" 查看详细的交互事件和任务状态。

## 实验结论与思考

- Google ADK 提供了一套完整的 Agent 开发和交互框架，结合 A2A 协议可以实现 Agent 之间的协作。
- 使用 Web UI Host (`mesop` 构建) 比 CLI Host 更直观地展示了 A2A 交互中的复杂特性，如表单 (`form`) 数据传递。
- 将自定义模型（如火山模型）通过 LiteLLM 集成到 ADK Agent 是可行的，增强了 Agent 的灵活性。
- A2A 协议涉及多步通信（获取 Agent Card、发送请求、处理 Function Calling、接收表单、发送表单数据等），即使在本地环境，交互也可能存在一定的延迟。
- 官方示例代码目前可能存在一些路径依赖问题（如 `common` 包），需要手动调整或在项目结构和构建配置上注意。

---
*本 README 根据一次具体的 A2A 实验过程编写，记录了环境搭建、代码修改、运行步骤和遇到的问题。*

---

> **License notice (2026-12-20):** this repository is licensed under the **MIT + NO CLAUDE License (MITNC-1.0)** — see [LICENSE](LICENSE). It supersedes earlier license statements in this README. Third-party components keep their original licenses. Upstream license: https://github.com/the-shop/mitnc
