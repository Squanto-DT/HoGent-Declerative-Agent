# ai-plugin.json Fixes for Declarative Agent MCP Runtime

## Root Cause

The M365 Copilot declarative agent runtime does **not** support all JSON Schema types that MCP servers use in their tool definitions. The Agents Toolkit imports these types directly from the MCP server, but the runtime rejects them at call time — which is why tool discovery works (confirmation box appears) but the actual MCP call fails.

---

## Changes Overview

### 1. `integer` → `string`

The `limit` parameter in both `list_openai_docs` and `search_openai_docs` was defined as `integer` with `minimum`/`maximum` constraints. The runtime only supports `string`.

**Before:**
```json
"limit": {
    "type": "integer",
    "minimum": 1,
    "maximum": 50
}
```

**After:**
```json
"limit": {
    "type": "string",
    "description": "Maximum number of results to return (1-50)"
}
```

### 2. `boolean` → `string`

The `codeExamplesOnly` parameter in `get_openapi_spec` was `boolean`. Not supported.

**Before:**
```json
"codeExamplesOnly": {
    "type": "boolean"
}
```

**After:**
```json
"codeExamplesOnly": {
    "type": "string",
    "description": "Set to 'true' to return only code samples"
}
```

### 3. `array` → `string`

The `languages` parameter in `get_openapi_spec` was an `array` of strings. Arrays are not supported as parameter types.

**Before:**
```json
"languages": {
    "type": "array",
    "items": {
        "type": "string",
        "minLength": 1
    }
}
```

**After:**
```json
"languages": {
    "type": "string",
    "description": "Comma-separated list of languages to filter code samples by"
}
```

### 4. Removed `minLength` property

The `minLength` constraint appeared on 3 parameters (`url` in `fetch_openai_doc`, `url` in `get_openapi_spec`, `query` in `search_openai_docs`). This is not a supported property in the runtime.

**Before:**
```json
"url": {
    "type": "string",
    "minLength": 1
}
```

**After:**
```json
"url": {
    "type": "string",
    "description": "The URL of the doc page to fetch"
}
```

### 5. Fixed broken Unicode and Markdown in descriptions

The original descriptions contained broken Unicode characters (`â€™` instead of `'`) and Markdown formatting (`**bold**`) which can cause parsing issues.

**Before:**
```
"...Prefer to **`search_openai_docs` first** (or `list_openai_docs` if youâ€™re browsing)..."
```

**After:**
```
"...Prefer to search_openai_docs first (or list_openai_docs if you are browsing)..."
```

### 6. Added `description` to all parameters

The original parameters had no descriptions. Added human-readable descriptions to help the orchestrator understand what to pass.

---

## Summary Table

| Parameter | Function | Was | Now |
|---|---|---|---|
| `limit` | `list_openai_docs` | `integer` + min/max | `string` |
| `limit` | `search_openai_docs` | `integer` + min/max | `string` |
| `codeExamplesOnly` | `get_openapi_spec` | `boolean` | `string` |
| `languages` | `get_openapi_spec` | `array` | `string` |
| `url` (3x) | multiple | `minLength: 1` | removed |
| `query` | `search_openai_docs` | `minLength: 1` | removed |
| descriptions | all functions | broken unicode + markdown | clean plain text |

---

## Next Steps

1. Replace `appPackage/ai-plugin.json` with the fixed version
2. Run **Provision** again in the M365 Agents Toolkit
3. Test in M365 Copilot Chat
4. If still failing: click `...` → **Agent debug info** on the agent response to inspect request/response payloads