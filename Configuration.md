In this section, you will find configuration tips.

### How to reuse Chat Across Vim Sessions

In case you would like to restore the same conversation from the file, here's how to configure it:

```vim
let g:vim_ai_chat = {
\  "ui": {
\    "open_chat_command": "below new /tmp/last_conversation.aichat",
\  },
\}
```

You can store conversations in `.aichat` files and open them later if you need to work with multiple chat sessions, having your own prompt templates, etc.
