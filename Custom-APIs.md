To configure vim-ai to use a different API, it have to be OpenAI-compatible. Here is a list of cool projects/services providing such APIs:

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

### [FastChat](https://github.com/lm-sys/FastChat)

### [LocalAI](https://github.com/mudler/LocalAI)

### [LittleLLM](https://github.com/BerriAI/litellm)

### [Azure OpenAI Service](https://learn.microsoft.com/en-us/azure/ai-services/openai/overview)

### [Mozilla-Ocho/llamafile](https://justine.lol/oneliners/)