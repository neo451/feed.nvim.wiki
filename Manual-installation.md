Using older versions of [lazy.nvim] or other managers without `luarocks` support.
First, you need to declare these dependencies:
```lua
return {
    'neo451/feed.nvim',
    dependencies = {
      'neo451/treedoc.nvim',
      'stevearc/conform.nvim',
      'j-hui/fidget.nvim',
      'nvim-lua/plenary.nvim',
      'nvim-treesitter/nvim-treesitter',
    }
    opts = {}
}
```
Then, manually install [mpeterv/sha1](https://luarocks.org/modules/mpeterv/sha1) and [golgote/neturl](https://github.com/golgote/neturl)
You can just put the one lua file on your runtimepath, or use luarocks.