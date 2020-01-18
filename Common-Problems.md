My aim is for this space to be a place where common problems can be logged specifically related to `coc-metals`. If you're a vim user, you know that at times configuration may clash and small issues can drive one mad. Here is a list of issues that I've come across that might save you a headache.

## Odd highlighting in floating windows when using Neovim
![Odd highlighting in floating windows](https://i.imgur.com/JUtdTgl.png)

Thanks to the wisdom of @joshdick, here is an example of how to fix this. The example may need to change a bit for your desired theme, but you can get an idea from this and read the context [here](https://github.com/joshdick/onedark.vim/issues/197).

```vim
" onedark.vim override: Don't set a background color when running in a terminal;
" just use the terminal's background color
if (has("autocmd") && !has("gui_running"))
  augroup colors
    autocmd!
    let s:white = { "gui": "#ABB2BF", "cterm": "145", "cterm16": "7"}
    autocmd ColorScheme * call onedark#set_highlight("Normal", { "fg": s:white }) "No `bg` setting
  augroup END
endif

```

If you can't figure out how to make it work you can set the following setting in `:CocConfig`

```json
  "coc.preferences.enableFloatHighlight": false
```
This setting will turn off all highlighting in your floating window which makes the odd highlighting no longer an issue. Still not ideal, but better than the odd highlighting.

## Unable to get the correct workspace set

Take a look at the [Using workspaceFolders section of the coc.nvim wiki](https://github.com/neoclide/coc.nvim/wiki/Using-workspaceFolders). It may be that you need to change the following configuration value.

```json
"coc.preferences.rootPatterns" settings, which default to [".vim", ".git", ".hg", ".projections.json"]
```
This could be causing `coc.nvim` to recognize a different directory as your root than what you desire.
