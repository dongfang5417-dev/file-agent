# 文件整理助手

读取一个文件夹里的资料，用 AI 总结内容、提取待办事项，并给出分类建议。

## 功能
- 支持 txt、md、csv、docx、pdf（扫描版 PDF 除外）
- AI 通过工具调用自己列出并读取文件
- 待办分为“我的”和“别人的”
- 不修改原资料，结果写入 `整理报告.md`

## 运行方法
1. 安装 uv
2. 新建 `.env` 文件，填写：

```
API_KEY=你的密钥
BASE_URL=接口地址
MODEL=模型名称
```

3. 运行：

```
uv run --with openai --with pypdf --with python-docx --env-file .env file_agent.py 测试资料
```

## 注意
文件内容会发送给 AI 服务商，请不要放敏感资料。