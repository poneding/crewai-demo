# crewai-demo

## 安装 crewai

貌似在 python3.14 版本安装 crewai 有版本冲突问题。

所以我们使用 python3.12 安装：

```bash
uv tool install --python 3.12 crewai
```

## 使用 crewai

1. 创建项目：

```bash
crewai create crew first_demo
```

2. 进入项目目录，安装依赖：

```bash
cd first_demo
crewai install
```

3. 配置 .env 文件:

```env
MODEL=gpt-4
OPENAI_API_KEY=your_openai_api_key
```

4. 运行项目：

```bash
crewai run
```
