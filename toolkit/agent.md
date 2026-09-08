# Claude Code

## 模型配置

`~/.claude/settings.json`

```json
{
  "env": {
    "ANTHROPIC_AUTH_TOKEN": "sk-a28b17b47cc4427ab4d326a865f76949",
    "ANTHROPIC_BASE_URL": "https://api.deepseek.com/anthropic",
    "ANTHROPIC_MODEL": "deepseek-v4-pro[1m]",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "deepseek-v4-pro[1m]",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "deepseek-v4-pro[1m]",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "deepseek-v4-flash",
    "CLAUDE_CODE_SUBAGENT_MODEL": "deepseek-v4-flash",
    "CLAUDE_CODE_MAX_OUTPUT_TOKENS": "32000",
    "CLAUDE_CODE_EFFORT_LEVEL": "max"
  }
}
```

## MCP

方法1：直接编辑`~/.claude.json`（`user`全局配置、`local`项目配置）或`项目根目录/.mcp.json`（`project`项目配置）

方法2：在命令行进行操作：

```bash
# 添加、删除MCP服务器
claude mcp add --help
claude mcp add --transport sse --scope user burp "http://127.0.0.1:9876"
claude mcp remove burp

# 启用/禁用
claude mcp enable burp
claude mcp disable burp
```

方法3：在TUI操作：

```bash
/mcp --help
```



