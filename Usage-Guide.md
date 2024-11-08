# Basic Usage

* To see actions available in the current context:
  * Either use `:Feed <Tab>` to see the completions
  * Or use `:Feed <Enter>` to see and select

* To give arguments to a command, for example `Feed add_feed` which is a function that takes three parameters: url, name and tags,
  * Either do `:Feed add_feed neovim.io/news.xml neovim tech,editor` ( has limitations for now )
  * Or just type the `:Feed add_feed` alone, and follow the prompt

# Feed Management
There are three ways of adding feed and update them.
* In bulk
  1. Pass your feeds as list of url and tags in setup
  2. Use `Feed update` to update all the feeds in the db
```lua
require"feed".setup{
  feeds = {
     -- These three styles all work
     "neovim.io/news.xml",
     "https://neovim.io/news.xml",
     { "https://neovim.io/news.xml", name = "Neovim News", tags = { "tech", "news" } },
   }
 }
```

* One by one
  * Use `Feed add_feed` to add feed to the db
  * Use `Feed update_feed` to update a feed
* From opml
  * Use `Feed load_opml` to import your opml file
  * Use `Feed export_opml` to export your opml file to load in other readers

# Feed Searching

1. DSL query

- use `Feed search` to filter your feeds
- Grammar
  - no modifier means `regex`, searches entries' title
    - `!` at the begennig means reverse match
    - `=` is also regex but matches the entries' feed
  - `+` means `must_have`, searches entries' tags
  - `-` means `must_not_have`, searches entries' tags
  - `@` means `date`, searches entries' date
    - `2015-8-10` searches only entries after the date
    - `2-months-ago` searches only entries within two months from now
    - `1-year-ago--6-months-ago` means entries in the period
  - `#` means `limit`, limits the number of entries
  - Example: `Feed search +blog +unread -star @6-months-ago #10 zig !rust` shows 10 entries with tags blog and unread, without tag star, and are published within 6 month, making sure they have zig and not rust in the title.
  - the default qeury is `+unread @6-months-ago`

2. Live grep

- use `Feed grep` to use telescope's `live_grep` (requires `ripgrep`) to do fulltext search accross your database.
- use `Feed telescope` to search through the titles of your database.
