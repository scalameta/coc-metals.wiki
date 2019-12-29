My aim is for this space to be a place where common problems can be logged specifically related to `coc-metals`. If you're a vim user, you know that at times configuration may clash and small issues can drive one mad. Here is a list of issues that I've come across that might save you a headache.

### Odd highlighting in floating windows
![Odd highlighting in floating windows](https://i.imgur.com/JUtdTgl.png)

This has driven me mad, and I haven't found a good solution yet. I've started a conversation about it in [neovim](https://github.com/neovim/neovim/issues/11585) and it seems to be some highlighting group that is being added by `coc.nvim`. There was also a conversation had in multiple places there, one can be found [here](https://github.com/neoclide/coc.nvim/issues/1248) saying that it needs to be the theme that implements the color group. However, it seems that no one is able to figure out what the color group is. Currently, I see two ways to get around this until it's figured out. You can either use Vim instead of Neovim, or you can set the following setting in `:CocConfig`

```json
  "coc.preferences.enableFloatHighlight": false
```
This setting will turn off all highlighting in your floating window which makes the odd highlighting no longer an issue. Still not ideal, but better than the odd highlighting.

### OnTypeFormatting not working as expected 

As seen in the gif below, when you exit insert mode, a new line is being sent from `coc.nvim` to the server, which is incorrect. Metals then assumes you indeed hit enter, are on a new line, and then sends a new pipe. This needs to be fixed in `coc.metals` to work correctly. There is a ticket [here](https://github.com/neoclide/coc.nvim/issues/1363).
![On type formatting](https://user-images.githubusercontent.com/13974112/71555876-e2cb6a00-2a30-11ea-8162-b692a0d76992.gif)
