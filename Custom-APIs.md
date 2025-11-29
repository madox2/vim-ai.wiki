To configure vim-ai to use a different API, it have to be OpenAI-compatible. Here is a list of cool projects/services providing such APIs:

### [Lambda Inference](https://lambdalabs.com/inference)

See Lambda's tutorial on
[Integrating the Lambda Inference API into Vim](https://docs.lambdalabs.com/education/programming/vim-ai-inference-api/).
You can apply for
[free credits](https://lambdalabs.com/vim-ai-tutorial-cloud-credit) to try
vim-ai using the Lambda Inference API.

### [OpenRouter](https://openrouter.ai/)

```vim
let g:vim_ai_chat = {
\  "options": {
\    "endpoint_url": "https://openrouter.ai/api/v1/chat/completions",
\    "model": "meta-llama/llama-3.3-70b-instruct",
\  },
\}
let g:vim_ai_complete = {
\  "options": {
\    "endpoint_url": "https://openrouter.ai/api/v1/chat/completions",
\    "model": "meta-llama/llama-3.3-70b-instruct",
\  },
\}
let g:vim_ai_edit = {
\  "options": {
\    "endpoint_url": "https://openrouter.ai/api/v1/chat/completions",
\    "model": "meta-llama/llama-3.3-70b-instruct",
\  },
\}
```

### [LiteLLM](https://github.com/BerriAI/litellm)

### [llama-cpp-python](https://github.com/abetlen/llama-cpp-python)

```sh
CMAKE_ARGS="-DLLAMA_CUBLAS=on" pip install 'llama-cpp-python[server]'
wget https://huggingface.co/TheBloke/CodeLlama-13B-Instruct-GGUF/resolve/main/codellama-13b-instruct.Q5_K_M.gguf
python3 -m llama_cpp.server --n_gpu_layers 100 --model codellama-13b-instruct.Q5_K_M.gguf
```

```vim
let g:vim_ai_chat = {
\  "options": {
\    "endpoint_url": "http://localhost:8000/v1/chat/completions",
\    "enable_auth": 0,
\  },
\}
```

### [ollama](https://github.com/ollama/ollama)

Ollama's OpenAI compatibility is still experimental, check their status [here](https://github.com/ollama/ollama/blob/main/docs/openai.md).

```vim
let s:vim_ai_endpoint_url = "http://localhost:11434/v1/chat/completions"
let s:vim_ai_model = "mistral-nemo:12b-instruct-2407-q6_K"
let s:vim_ai_temperature = 0.3

let s:vim_ai_chat_config = #{
\  engine: "chat",
\  options: #{
\    model: s:vim_ai_model,
\    temperature: s:vim_ai_temperature,
\    endpoint_url: s:vim_ai_endpoint_url,
\    enable_auth: 0,
\    max_tokens: 0,
\    request_timeout: 60,
\  },
\  ui: #{
\    code_syntax_enabled: 1,
\  },
\}

let s:vim_ai_edit_config = #{
\  engine: "chat",
\  options: #{
\    model: s:vim_ai_model,
\    temperature: s:vim_ai_temperature,
\    endpoint_url: s:vim_ai_endpoint_url,
\    enable_auth: 0,
\    max_tokens: 0,
\    request_timeout: 60,
\  },
\  ui: #{
\    paste_mode: 1,
\  },
\}

let g:vim_ai_chat = s:vim_ai_chat_config
let g:vim_ai_complete = s:vim_ai_edit_config
let g:vim_ai_edit = s:vim_ai_edit_config
```

### [FastChat](https://github.com/lm-sys/FastChat)

### [LocalAI](https://github.com/mudler/LocalAI)

### [Azure OpenAI Service](https://learn.microsoft.com/en-us/azure/ai-services/openai/overview)

To use Azure OpenAI, you can use a custom `endpoint_url` with, e.g.,
```vim
let g:vim_ai_chat = {
\  "provider": "openai",
\  "prompt": "",
\  "options": {
\    "endpoint_url": "https://<Azure OpenAI Instance Name>.openai.azure.com/openai/deployments/<Deployment Name>/chat/completions?api-version=<API verion>",
...
\ }
```
This will use the API-key provided in `$OPENAI_API_KEY`

If you cannot use `$OPENAI_API_KEY` for the Azure key, e.g., because you need vanilla OpenAI at the same time, you can use a custom `token_load_fn` to load the token from another environment variable, e.g.,
```vim
let g:vim_ai_chat = {
\  "provider": "openai",
\  "prompt": "",
\  "options": {
\    "endpoint_url": "https://<Azure OpenAI Instance Name>.openai.azure.com/openai/deployments/<Deployment Name>/chat/completions?api-version=<API verion>",
\    "token_load_fn": "echo $AZURE_OPENAI_API_KEY",
...
\ }
```

### [Mozilla-Ocho/llamafile](https://justine.lol/oneliners/)