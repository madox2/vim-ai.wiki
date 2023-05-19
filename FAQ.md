### How does vim-ai use AI?

vim-ai uses OpenAI's API to generate responses.

### Do I need an OpenAI account to use this plugin?

Yes, you will need to set up an [account](https://platform.openai.com/signup) and obtain an [API key](https://platform.openai.com/account/api-keys).

### Is API usage free?

No, usage of the API is not free, but the cost is reasonable. See [pricing](https://openai.com/pricing).

### What data is shared?

vim-ai shares prompts, which include instructions and visually selected code, and chat content.

### Is content of files shared?

No, unless you have explicitly selected and included the code in a prompt.

### Syntax highlighting in telescope previews

Add to your vim config:

```vim
lua require'plenary.filetype'.add_table({extension = {['aichat'] = 'markdown'}})
```
