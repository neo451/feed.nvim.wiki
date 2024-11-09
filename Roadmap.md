# 1.0 a stable, simple and local reader
  - [x] handle mainstream feed versions 
    - [x] rss
    - [x] json
    - [x] atom
  - [ ] stable feed fetching *WIP*
  - [ ] opml support
    - [x] import/export simple opml files
    - [x] test import of big opml entries, enable to fetch all and format them correctly
       - https://github.com/paulirish/frontend-feeds
       - https://github.com/sturobson/myRSS/blob/master/subscriptions.xml
    - [ ] support nested opml files
  - [ ] main UI
     - [x] FeedIndex
     - [x] FeedEntry
     - [ ] WinBar
  - [x] telescope like extensible API
  - [ ] searching and filtering
    - [x] search grammar of `elfeed`
    - [ ] `rg` based live_grep
      - [x] Telescope
      - [ ] native
  - [ ] basic integrations
    - [x] search
      - [x] telescope.nvim
      - [ ] fzf.vim
    - [x] notifications
      - [x] fidget.nvim
      - [x] nvim-notify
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
   - [ ] folders of feed views like `newsboat`
   - [ ] expose API for other plugins
     - show entries in dashboard plugins
     - statusline progress?
- [ ] read `newsboat` configs and feeds for better migration
- [ ] support expressive callbacks and hooks for user hacking
- [ ] deep integrations and extensions
   - [ ] Rsshub integration
   - [ ] like [elfeed-org](https://github.com/remyhonig/elfeed-org), allow feed management by markup files
   - [ ] zenmode.nvim
   - [ ] w3m.vim
   - [ ] ChatGPT.nvim / openai-lua lib
   - [ ] render-markdown.nvim 
- [ ] web interface like `elfeed-web`
   - [ ] [lapis](https://leafo.net/lapis/reference.html)?





