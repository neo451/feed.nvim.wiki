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
     - [ ] validate db
  - [x] Extensible API
     - [x] get_entry | show_entry
     - [x] autocmd events
     - [ ] hooks to run before saving entry
  - [x] Search
    - [x] search grammar of `elfeed`
  - [ ] Integrations
    - [ ] image rendering
      - [ ] image.nvim
      - [ ] wait for neovim native!
    - [x] search engine
      - [x] telescope.nvim
      - [x] mini.pick
      - [x] fzf-lua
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
   - self hosted ones, priority
     - [x] Tiny Tiny Rss
     - [ ] fresh rss
     - [ ] miniflex
   - [ ] Inoreader/Old reader/Feedly...
- [ ] web interface like `elfeed-web`
   - [ ] build with libuv
- [ ] more customizable UI
   - [ ] filetree view of feed
     - [nui.tree](https://github.com/MunifTanjim/nui.nvim/tree/main/lua/nui/tree)
- [ ] read `newsboat` configs and feeds for better migration
- [ ] Integrations and extensions
   - show entries in dashboard plugins
   - statusline progress?
- [ ] Markup as OPML
   - like [elfeed-org](https://github.com/remyhonig/elfeed-org)
   - allow feed management by markup files, write rules in embeded code blocks to filter that feed or that tag group!






