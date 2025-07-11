For copilot chat in vim I was using wonderful ***DanBradbury/copilot-chat.vim*** plugin.

Then, I tried to integrate with vim-ai using providers api. By lifting some code from the above Dan's plugin I was able to write a vim-ai provider for copilot [https://github.com/madox2/vim-ai?tab=readme-ov-file#providers](https://github.com/madox2/vim-ai?tab=readme-ov-file#providers)

Here is what I did. Below is my code for vim-ai provider that provides copilot-chat within vim-ai infrastructure.  
It's ugly and as you can see it heavily leverages [https://github.com/DanBradbury](https://github.com/DanBradbury) plugin by calling `vim.command("call copilot_chat#auth#verify_signin()")`  
but you could copy the code from Dan's plugin and then you will have a self sufficient code for vim-ai.  
For that provider to work you would need to configure few things in your vimrc

Here is my vimrc related abstract

```vimscript
    let g:copilot_chat_endpoint_root = 'https://api.githubcopilot.com'
    " old endpoint base
    " let g:copilot_chat_endpoint_root = 'https://copilot-proxy.githubusercontent.com'
    
    let g:vim_ai_copilot_chat = {
    \  "provider": "copilot",
    \  "prompt": "",
    \  "options": {
    \    "model": "gpt-4o-2024-11-20",
    \    "endpoint_url": g:copilot_chat_endpoint_root . "/chat/completions",
    \    "max_tokens": 0,
    \    "max_completion_tokens": 0,
    \    "temperature": 0.1,
    \    "request_timeout": 20,
    \    "stream": 1,
    \    "auth_type": "bearer",
    \    "token_file_path": $HOME . "/.vim/copilot-chat/.chat_token",
    \    "token_load_fn": "",
    \    "selection_boundary": "#####",
    \    "initial_prompt": s:vim_ai_chat_prompt,
    \  },
    \  "ui": {
    \    "paste_mode": 1,
    \  },
    \}
    let g:vim_ai_copilot_edit = {
    \  "provider": "copilot",
    \  "prompt": "",
    \  "options": {
    \    "model": "gpt-4o-2024-11-20",
    \    "endpoint_url": g:copilot_chat_endpoint_root . "/chat/completions",
    \    "max_tokens": 0,
    \    "max_completion_tokens": 0,
    \    "temperature": 0.1,
    \    "request_timeout": 20,
    \    "stream": 1,
    \    "auth_type": "bearer",
    \    "token_file_path": $HOME . "/.vim/copilot-chat/.chat_token",
    \    "token_load_fn": "",
    \    "selection_boundary": "#####",
    \    "initial_prompt": s:vim_ai_edit_prompt,
    \  },
    \  "ui": {
    \    "paste_mode": 1,
    \  },
    \}
    let g:vim_ai_copilot_complete = g:vim_ai_copilot_edit
    cal vim_ai_provider#Register('copilot', {
    \  'script_path': $HOME . '/.vim/plugged/vim-ai' . '/py/providers/copilot.py',
    \  'class_name': 'CopilotProvider',
    \})
    
    let g:vim_ai_chat = g:vim_ai_copilot_chat
    let g:vim_ai_complete = g:vim_ai_copilot_complete
    let g:vim_ai_edit = g:vim_ai_copilot_edit
```

Provider code for `$HOME/.vim/plugged/vim-ai/py/providers/copilot.py` below:

```python
    from collections.abc import Sequence, Mapping, Iterator
    from typing import Any
    import urllib.request
    import os
    import json
    import vim
    
    if "VIMAI_DUMMY_IMPORT" in os.environ:
        # TODO: figure out how to properly use imports/modules in vim, dev environment, pytest
        from py.types import AIMessage, AIResponseChunk, AIUtils, AIProvider, AICommandType, AIImageResponseChunk
    
    
    class CopilotProvider():
    
        def __init__(self, command_type: AICommandType, raw_options: Mapping[str, str], utils: AIUtils) -> None:
            self.utils = utils
            self.command_type = command_type
            raw_default_options = vim.eval(f"g:vim_ai_copilot_{command_type}")
            self.options = self._parse_raw_options({**raw_default_options, **raw_options})
    
        def _protocol_type_check(self) -> None:
            # dummy method, just to ensure type safety
            utils: AIUtils
            options: Mapping[str, str] = {}
            provider: AIProvider = CopilotProvider('chat', options, utils)
    
        def request(self, messages: Sequence[AIMessage]) -> Iterator[AIResponseChunk]:
            vim.command("call copilot_chat#auth#verify_signin()")
    
            options = self.options
            copilot_options = self._make_copilot_options(options)
            http_options = {
                'request_timeout': options['request_timeout'],
                'auth_type': options['auth_type'],
                'token_file_path': options['token_file_path'],
                'token_load_fn': options['token_load_fn'],
            }
    
            def _flatten_content(messages):
                for message in messages:
                    match message['role']:
                        case 'user' | 'system' | 'assistant':
                            message['content'] = '\n'.join(map(lambda c: c['text'], message['content']))
                return messages
    
            request = {
                'messages': _flatten_content(messages),
                **copilot_options
            }
            self.utils.print_debug("copilot: [{}] request: {}", self.command_type, request)
            url = options['endpoint_url']
            response = self._copilot_request(url, request, http_options)
    
            _choice_key = 'delta' if copilot_options['stream'] else 'message'
    
            def _get_delta(resp):
                choices = resp.get('choices') or [{}]
                return choices[0].get(_choice_key, {})
    
            def _map_chunk(resp):
                self.utils.print_debug("copilot: [{}] response: {}", self.command_type, resp)
                delta = _get_delta(resp)
                if delta.get('reasoning_content'):
                    # NOTE: support for deepseek's reasoning_content
                    return {'type': 'thinking', 'content': delta.get('reasoning_content')}
                if delta.get('content'):
                    return {'type': 'assistant', 'content': delta.get('content')}
                return None # invalid chunk, this occured in deepseek models
    
            def _filter_valid_chunks(chunk):
                return chunk is not None
    
            return filter(_filter_valid_chunks, map(_map_chunk, response))
    
        def _load_api_key(self):
            raw_api_key = self.utils.load_api_key(
                "COPILOT_API_KEY",
                token_file_path=self.options['token_file_path'],
                token_load_fn=self.options['token_load_fn'],
            )
            # The text is in format of "<api key>,<org id>" and the
            # <org id> part is optional
            elements = raw_api_key.strip().split(",")
            api_key = elements[0].strip()
            org_id = None
    
            if len(elements) > 1:
                org_id = elements[1].strip()
    
            return (api_key, org_id)
    
        def _parse_raw_options(self, raw_options: Mapping[str, Any]):
            if raw_options.get('enable_auth', 1) == "0":
                # raise error for users who don't use default value of this obsolete option
                raise self.utils.make_known_error("`enable_auth = 0` option is no longer supported. use `auth_type = none` instead")
    
            options = {**raw_options}
            options['request_timeout'] = float(options['request_timeout'])
            if self.command_type != 'image':
                options['max_tokens'] = int(options['max_tokens'])
                options['max_completion_tokens'] = int(options['max_completion_tokens'])
                options['temperature'] = float(options['temperature'])
                options['stream'] = bool(int(options['stream']))
            return options
    
        def _make_copilot_options(self, options):
            max_tokens = options['max_tokens']
            max_completion_tokens = options['max_completion_tokens']
            result = {
                'model': options['model'],
                'stream': options['stream'],
            }
            if options['temperature'] > -1:
                result['temperature'] = options['temperature']
    
            if max_tokens > 0:
                result['max_tokens'] = max_tokens
            if max_completion_tokens > 0:
                result['max_completion_tokens'] = max_completion_tokens
            return result
    
        def request_image(self, prompt: str) -> list[AIImageResponseChunk]:
            raise self.utils.make_known_error(f'google provider: image generation not implemented')
    
        def _copilot_request(self, url, data, options):
            RESP_DATA_PREFIX = 'data: '
            RESP_DONE = '[DONE]'
    
            auth_type = options['auth_type']
            headers = {
                "Content-Type": "application/json",
                "User-Agent": "VimAI",
            }
    
            if auth_type == 'bearer':
                (COPILOT_API_KEY, COPILOT_ORG_ID) = self._load_api_key()
                headers['Authorization'] = f"Bearer {COPILOT_API_KEY}"
    
                if COPILOT_ORG_ID is not None:
                    headers["Copilot-Organization"] =  f"{COPILOT_ORG_ID}"
            else:
                raise self.utils.make_known_error(f"Unsupported auth type: {auth_type} only bearer is supported")
    
            request_timeout=options['request_timeout']
            req = urllib.request.Request(
                url,
                data=json.dumps({ **data }).encode("utf-8"),
                headers=headers,
                method="POST",
            )
    
            with urllib.request.urlopen(req, timeout=request_timeout) as response:
                if not data.get('stream', 0):
                    yield json.loads(response.read().decode())
                    return
                for line_bytes in response:
                    line = line_bytes.decode("utf-8", errors="replace")
                    if line.startswith(RESP_DATA_PREFIX):
                        line_data = line[len(RESP_DATA_PREFIX):-1]
                        if line_data.strip() == RESP_DONE:
                            pass
                        else:
                            copilot_obj = json.loads(line_data)
                            yield copilot_obj
```