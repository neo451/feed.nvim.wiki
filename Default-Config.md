```lua
---@class feed._config
local default = {
   ---@type string
   db_dir = vim.fn.stdpath "data" .. "/feed",
   ---@type string
   colorscheme = vim.g.colorname,
   ---@type string
   date_format = "%Y-%m-%d",
   ---@type string
   rsshub_instance = "https://rsshub.app",
   ---@type string[]
   curl_params = {},
   options = {
      ---@type table<string, any>
      index = {
         swapfile = false,
         undolevels = -1,
         undoreload = 0,
         conceallevel = 0,
         signcolumn = "no",
         wrap = false,
         number = false,
         relativenumber = false,
         modifiable = false,
         listchars = "tab:> ,nbsp:+",
      },

      ---@type table<string, any>
      entry = {
         conceallevel = 3,
         concealcursor = "nvc",
         wrap = true,
         number = false,
         relativenumber = false,
         modifiable = false,
         filetype = "markdown",
      },
   },
   ---@type table[]
   layout = {
      -- TODO: validate
      {
         "date",
         width = 10,
         color = "Directory",
      },
      {
         "feed",
         width = 25,
         color = "Title",
      },
      {
         "tags",
         width = 25,
         color = "WhiteSpace",
      },
      {
         "title",
         width = 80,
         color = "@markup.strong",
      },
   },

   search = {
      default_query = "@6-months-ago +unread",
      backend = {
         "mini.pick",
         "telescope",
      },
   },

   progress = {
      backend = {
         "snacks",
         "fidget",
         "notify",
         "mini.notify",
         "native",
      },
   },

   ---@type feed.feed[]
   feeds = {},

   tag2icon = {
      pod = "📻",
      unread = "👀",
      read = "✅",
      star = "🌟",
      news = "📰",
      tech = "🦾",
      app = "📱",
      blog = "📝",
      email = "📧",
   },

   keys = {
      index = {
         _dot = ".",
         _undo = "u",
         show_entry = "<CR>",
         show_split = "<M-CR>",
         show_browser = "b",
         refresh = "r",
         search = "s",
         link_to_clipboard = "y",
         untag = "-",
         tag = "+",
         quit = "q",
      },
      entry = {
         show_browser = "b",
         show_next = "}",
         show_prev = "{",
         search = "s",
         untag = "-",
         tag = "+",
         quit = "q",
         link_to_clipboard = "y",
         urlview = "r",
         open_url = "gx",
      },
   },
}

```