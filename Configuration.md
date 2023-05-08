### How to automatically break lines in the Chat

More details in issue [#27](https://github.com/madox2/vim-ai/issues/27#issuecomment-1531992440)

```vim
let g:vim_ai_chat = {
\  "ui": {
\    "paste_mode": 0,
\  },
\}
autocmd FileType aichat setlocal textwidth=80
```

### How to reuse chat across vim sessions

In case you would like to restore the same conversation from the file, here's how to configure it:

```vim
let g:vim_ai_chat = {
\  "ui": {
\    "open_chat_command": "below new /tmp/last_conversation.aichat",
\  },
\}
```

You can store converhttps://github.com/madox2/vim-ai/wiki/Configuration/_editsations in `.aichat` files and open them later if you need to work with multiple chat sessions, having your own prompt templates, etc.