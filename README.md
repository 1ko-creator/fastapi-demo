# FastAPI Demo

一个最小的 FastAPI 示例项目：一个接口、一份依赖清单，用来跑通「本地开发 → Git 提交 → 推送 GitHub」的完整流程。

## 环境要求

- Python 3.10+
- Git

## 安装依赖

```bash
# 创建并激活虚拟环境（Windows PowerShell）
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# 安装依赖
pip install -r requirements.txt
```

## 启动服务

```bash
uvicorn main:app --reload
```

启动后访问：

- 接口地址：http://127.0.0.1:8000/
- 交互式文档：http://127.0.0.1:8000/docs

预期返回：

```json
{"msg": "hello fastapi"}
```

## 目录说明

| 路径 | 说明 |
| --- | --- |
| `main.py` | 应用入口，定义 FastAPI 实例与路由 |
| `requirements.txt` | 依赖清单，用 `pip install -r` 安装 |
| `.venv/` | 本地虚拟环境，已在 `.gitignore` 中排除，不纳入版本管理 |
| `.idea/` | PyCharm 工程配置，不纳入版本管理 |

## 常用 Git 命令

```bash
git add -A
git commit -m "说明这次改了什么"
git push
```