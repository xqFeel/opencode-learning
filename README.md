# opencode-learning

win11 → vscode → opencode

# [superMemory](https://supermemory.ai/docs/intro)


```jsonc
{
  "apiKey": "sm_YOU_SUPERMEMORY_API_KEY", // Or use SUPERMEMORY_API_KEY env var
  "similarityThreshold": 0.6, // Minimum match score (0-1)
  "maxMemories": 5, // Memories per injection
  "maxProjectMemories": 10, // Project memory listings
  "maxProfileItems": 5, // Profile facts injected
  "injectProfile": true, // Include user preferences in context
  "containerTagPrefix": "opencode", // Tag prefix for scoping
  "compactionThreshold": 0.8, // Context usage ratio for summarization
}
```

# MCP

## Chrome DevTools MCP + Puppeteer

> 浏览器 + 自动化服务

```jsonc
// opencode.json
"mcp":{
    // ...
    "Chrome DevTools MCP": {
      "enabled": true,
      "type": "local",
      "command": ["npx", "-y", "chrome-devtools-mcp@latest"],
      "environment": {}
    },
    "Puppeteer": {
        "enabled": true,
        "type": "local",
        "command": ["npx", "-y", "@modelcontextprotocol/server-puppeteer"],
        "environment": {}
    }
    // ...
}
```

## [pencil](https://docs.pencil.dev/)

> UI设计工具

```bash
npm install -g @pencil.dev/cli  # 报错可以加引号再尝试
```

```jsonc
// opencode.json
"mcp":{
    // ...
    "pencil": {
        "enabled": true,
        "type": "local",
        "command": [
            "E:\\application\\Pencil\\resources\\app.asar.unpacked\\out\\mcp-server-windows-x64.exe", // 工具的setting->mcp右下角有配置信息
            "--app",
            "desktop"
        ],
        "environment": {}
    },
    // ...
}

```


# 使用场景

```

projects/
│
├── .opencode/
│   ├── skills/
│   ├── mcps/
│   └── agents/
│
├── project1/
│   ├── web/
│   ├── UI/
│   ├── test/
│   └── balabala/
│
└── project2/
    ├── balabala/
    └── balabala/

```

