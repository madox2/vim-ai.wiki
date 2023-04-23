This is a collection of custom commands that can be implemented using exposed vim-ai functions. To use it, simply add it to your `.vimrc` or `init.vim` file.

Related documentation:
- https://github.com/madox2/vim-ai#custom-commands

### Suggest a git commit message

**Usage:** Run `:GitCommitMessage`

**Tip:** Run `:AIR` or hit your keyboard shortcut to redo AI command and get an alternative suggestion.

```vim
" custom command suggesting git commit message, takes no arguments
function! GitCommitMessageFn()
  let l:diff = system('git --no-pager diff --staged')
  let l:prompt = "generate a short commit message from the diff below:\n" . l:diff
  let l:range = 0
  let l:config = {
  \  "engine": "chat",
  \  "options": {
  \    "model": "gpt-3.5-turbo",
  \    "initial_prompt": ">>> system\nyou are a code assistant",
  \    "temperature": 1,
  \  },
  \}
  call vim_ai#AIRun(l:range, l:config, l:prompt)
endfunction
command! GitCommitMessage call GitCommitMessageFn()
```
