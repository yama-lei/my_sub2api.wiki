# Codex配置详解

## 通用配置
### 基础配置
```config.toml
model_provider = "OpenAI"
model = "gpt-5.6-luna"
review_model = "gpt-5.6-luna"
disable_response_storage = true
model_catalog_json = "~/.codex/codex-models.json"
network_access = "enabled"
windows_wsl_setup_acknowledged = true
```

### 添加Provider 
方案一： 把apikey单独写入到auth.json文件中
```config.toml
[model_providers.OpenAI]
name = "OpenAI"
base_url = "https://sub2api.rayama.site"
wire_api = "responses"
requires_openai_auth = true
```
在auth.json里面添加key
```auth.json
{
"OPENAI_API_KEY":your-key"
}
```

方法二： 把key加入到config.toml文件里面
```config.toml
[model_providers.OpenAI]
name = "openai"
base_url = "https://sub2api.rayama.site"
wire_api = "responses"
experimental_bearer_token = "your-apikey"
```
## 生图配置
### image_gen
Codex Client内置了Imagen skills，告诉LLM有三种途径来生成图片：
- 内置image_gen工具
- CLI/API调用生图

但是把sub2api接入到codex时，codex client不会给agent注入image_gen的工具，可以在配置文件中加上这些内容：
```config.toml
[imagegen]
provider = "OpenAI"
model = "gpt-image-2.5.-sunbrust"
out_path = "~/.codex/images"
base_url = "https://sub2api.rayama.site"
api_key_env = "IMAGEGEN_API_KEY"
```


```auth.json
{
"IMAGEGEN_API_KEY":"xxxx"
}

> 但是实测无法显示出图片的位置？因此有待考察.
```



## 远程压缩和本地压缩
**请将provider的名字设置为OpenAI以使用remote compact**,remote compact的效果通常比local compact要好

## 切换Provider保持历史对话不丢
原理很简单，把要用的provider叫做"OpenAI"就行（叫做其他的也行，只要不变即可，叫做OpenAI是为了使用remote compact）

