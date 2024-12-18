```lua


---@class feed._config
local default = {
   ---@type string
   db_dir = vim.fn.stdpath("data") .. "/feed",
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
         list = false,
         statuscolumn = " ",
      },

      ---@type table<string, any>
      entry = {
         conceallevel = 3,
         concealcursor = "nvc",
         wrap = true,
         number = false,
         relativenumber = false,
         modifiable = false,
         list = false,
         spell = false,
         statuscolumn = " ",
      },
   },
   ---@type table[]
   layout = {
      {
         "date",
         width = 10,
         color = "FeedDate",
      },
      {
         "feed",
         width = 25,
         color = "FeedTitle",
      },
      {
         "tags",
         width = 15,
         color = "FeedTags",
      },
      {
         "title",
         width = 80,
         color = "FeedTitle",
      },
      {
         "last_updated",
         right = true,
         width = 0,
         color = "FeedDate",
      },
      {
         "query",
         right = true,
         width = 0,
         color = "FeedLabel",
      },
   },

   search = {
      default_query = "@6-months-ago +unread",
      backend = {
         "mini.pick",
         "telescope",
         "fzf-lua",
      },
   },

   progress = {
      backend = {
         "fidget",
         "nvim-notify",
         "mini.notify",
         "snacks",
         "native",
      },
   },

   data = {
      backend = "local",
   },

   ---@type feed.feed[]
   feeds = {},

   integrations = {
      telescope = {},
   },

   tag2icon = {
      enabled = false,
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
         hints = "?",
         _dot = ".",
         _undo = "u",
         entry = "<CR>",
         split = "<M-CR>",
         browser = "b",
         refresh = "r",
         search = "s",
         yank_url = "y",
         untag = "-",
         tag = "+",
         quit = "q",
      },
      entry = {
         hints = "?",
         browser = "b",
         next = "}",
         prev = "{",
         full = "f",
         search = "s",
         untag = "-",
         tag = "+",
         quit = "q",
         urlview = "r",
         yank_url = "y",
         open_url = "gx",
      },
   },
}

```