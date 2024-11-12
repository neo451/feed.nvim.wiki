# 1.0 a stable, simple and local reader
  - [x] handle mainstream feed versions 
    - [x] rss
    - [x] json
    - [x] atom
  - [ ] stable feed fetching and handling *WIP* [1000/1200]
  - [ ] opml support
    - [x] import/export simple opml files
    - [x] test import of big opml entries
       - https://github.com/paulirish/frontend-feeds
       - https://github.com/sturobson/myRSS/blob/master/subscriptions.xml
    - [ ] support nested opml files
  - [x] main UI
     - [x] FeedIndex
     - [x] FeedEntry
     - [x] WinBar
  - [ ] database
     - [x] lazy load entries by tags and date filter
     - [ ] strong simulation test
     - [ ] validate and metadata file
  - [x] telescope like extensible API
     - [ ] get_entry | show_entry
     - [ ] db iter | filter | tag | untag
     - [ ] on_attach(map) | on_fetch(entry)
     - [ ] tutorial on autotags, write rules
     - [ ] tutorial on custom actions | podcast | glow | w3m | pandoc
  - [x] search
    - [x] search grammar of `elfeed`
  - [ ] Integrations
    - [x] search
      - [x] telescope.nvim
    - [x] notifications
      - [x] fidget.nvim
      - [x] nvim-notify
      - [x] mini-notify
    - [ ] formatter
      - [x] conform.nvim
      - [ ] none-ls.nvim
    - [x] urlview.nvim -> ended up as a custom implementaion
  - [ ] A Getting-started guide

# 2.0 a full-featured web feed reader
- [ ] handle old and esoteric feed formats
   - [ ] all feed types supported by [feedparser](https://github.com/kurtmckee/feedparser/blob/b3f6498bb50c59ccbc3d4ab0e4fac5687da2dea0/feedparser/api.py#L53)
- [ ] feed-crawler.lua 
  - reference: https://github.com/DBeath/feedsearch-crawler
- [ ] act as feed service client
   - [ ] Tiny Tiny Rss
   - [ ] Inoreader/Old reader/Feedly...
- [ ] more customizable UI
   - [ ] filetree view of feed
     - like `newsboat` 
     - [nui.tree](https://github.com/MunifTanjim/nui.nvim/tree/main/lua/nui/tree)
- [ ] read `newsboat` configs and feeds for better migration
- [ ] support expressive callbacks and hooks for user hacking
- [ ] Integrations and extensions
   - [ ] expose API for other plugins
     - show entries in dashboard plugins
     - statusline progress?
   - [ ] Rsshub integration
   - [ ] like [elfeed-org](https://github.com/remyhonig/elfeed-org), allow feed management by markup files
   - [ ] zenmode.nvim
   - [ ] w3m.vim
   - [ ] ChatGPT.nvim / openai-lua lib
   - [ ] render-markdown.nvim 
- [ ] web interface like `elfeed-web`
   - [ ] [lapis](https://leafo.net/lapis/reference.html)?
   - [ ] [markdown-preview.nvim](https://github.com/iamcco/markdown-preview.nvim)





