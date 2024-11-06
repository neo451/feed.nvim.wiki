# Basic Usage

## see actions available in the current context:
Either use `:Feed <Tab>" to see the completions
    
    ![b2d2c018a91759c47189e33cc55f8d2](https://github.com/user-attachments/assets/dcf271e3-eeff-4387-8aee-4544e63a2940)

Or use `:Feed <Enter>" to see and select

    ![0475f6761b923b49b7f061882e03b12](https://github.com/user-attachments/assets/98c7c576-cd93-4bfb-8722-a12fa290e82f)

## API

For every action exposed, for example `Feed add_feed` which is a function that takes three parameters: url, name and tags,

You can either do `:Feed add_feed neovim.io/news.xml neovim tech,editor` ( has limitations for now )

Or just type the `:Feed add_feed` alone, and follow the prompt.

### Feed Management
- Pass your feeds as list of url and tags see [configurations](#configurations) below.
- Use `Feed update` to update all the feeds in the db
- Use `Feed add_feed` to add feed to the db
- Use `Feed update_feed` to update a feed
- Use `Feed load_opml` to import your opml file
- Use `Feed export_opml` to export your opml file to load in other readers

### Feed Searching

1. DSL query

- *WIP*: Will support all the syntax of elfeed, for now see [elfeed](https://github.com/skeeto/elfeed/tree/master?tab=readme-ov-file#filter-syntax)'s description.
- use `s` in index buffer to filter your feeds, currently suports: regex, must_have(`+`), must_not_have(`-`), and date(`@`).

2. Live grep

- use `Feed grep` to use telescope's `live_grep` (requires `ripgrep`) to do fulltext search accross your database.
