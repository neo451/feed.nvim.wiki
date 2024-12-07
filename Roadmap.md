# 1.0 a stable, simple and local reader
  - [x] Mainstream feed format support 
    - [x] rss
    - [x] json
    - [x] atom
    - [x] lpeg date parsing
    - [ ] url resolver
       - [x] atom
       - [ ] rss with atom:base tags
  - [x] Stable feed fetching and handling *WIP* [1000/1200]
    - [x] http status code features: redirects, new loc, gone
    - [x] etag and last modified header
    - [x] none-blocking update with child process
  - [x] OPML
    - [x] import/export simple opml files
    - [x] test import of big opml entries
       - https://github.com/paulirish/frontend-feeds
       - https://github.com/sturobson/myRSS/blob/master/subscriptions.xml
    - [x] support nested opml files
  - [x] UI
     - [x] FeedIndex
     - [x] FeedEntry
     - [x] WinBar
  - [ ] Database
     - [x] lazy load entries by tags and date filter
     - [ ] strong simulation test
     - [ ] validate and metadata file
  - [x] Extensible API
     - [x] get_entry | show_entry
     - [x] autocmd events
     - [ ] autotags, rules for maping things
  - [x] Search
    - [x] search grammar of `elfeed`
  - [ ] Integrations
    - [ ] image rendering
      - [ ] image.nvim
      - [ ] wait for neovim native!
    - [x] search engine
      - [x] telescope.nvim
      - [x] mini.pick
      - [ ] fzf.vim
    - [x] notifications
      - [x] snacks.nvim
      - [x] fidget.nvim
      - [x] nvim-notify
      - [x] mini-notify
    - [x] urlview.nvim -> ended up as a custom implementaion
  - [x] Rsshub integration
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
   - [ ] Markup as OPML
     - like [elfeed-org](https://github.com/remyhonig/elfeed-org)
     - allow feed management by markup files, write rules in embeded code blocks to filter that feed or that tag group!
- [ ] web interface like `elfeed-web`
   - [ ] [lapis](https://leafo.net/lapis/reference.html)?
   - [ ] [markdown-preview.nvim](https://github.com/iamcco/markdown-preview.nvim)





