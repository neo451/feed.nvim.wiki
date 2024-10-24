# 1.0 a stable, simple and local reader
  - [x] handle mainstream feed versions 
    - [x] rss
    - [x] json
    - [x] atom
  - [x] main UI
     - [x] FeedIndex
     - [x] FeedEntry
  - [ ] opml support
    - [x] import/export simple opml files
    - [x] test import of big opml entries, enable to fetch all and format them correctly
       - https://github.com/paulirish/frontend-feeds
       - https://github.com/sturobson/myRSS/blob/master/subscriptions.xml
    - [ ] support nested opml files
  - [ ] searching and filtering
    - [ ] search grammar of `elfeed`
    - [ ] enhanced `/` to search all feed content like `newsboat`
  - [ ] basic integrations
    - [x] telescope.nvim
    - [x] urlview.nvim # ended up as a custom implementaion
    - [ ] render-markdown.nvim 
    - [ ] zenmode.nvim
    - [ ] w3m.vim
    - [ ] ChatGPT.nvim / openai-lua lib
  - [ ] Rsshub integration
  - [ ] A short and concise getting-started guide

# 2.0 a full-featured web feed reader
- [ ] handle old and esoteric feed formats
   - [ ] all feed types supported by [feedparser](https://github.com/kurtmckee/feedparser/blob/b3f6498bb50c59ccbc3d4ab0e4fac5687da2dea0/feedparser/api.py#L53)
- [ ] act as feed service client
   - [ ] Tiny Tiny Rss
   - [ ] Inoreader/Old reader/Feedly...
- [ ] more customizable UI
   - [ ] folders of feed views like `newsboat`
- [ ] read `newsboat` configs and feeds for better migration
- [ ] support expressive callbacks and hooks for user hacking
- [ ] deep integrations and extensions
   - [ ] like [elfeed-org](https://github.com/remyhonig/elfeed-org), allow feed management by markup files
- [ ] web interface like `elfeed-web`
   - [ ] [lapis](https://leafo.net/lapis/reference.html)?





