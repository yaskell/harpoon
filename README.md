# About this fork

> [!WARNING]
> This fork is experimental and not fully ready yet.

[Harpoon](https://github.com/ThePrimeagen/harpoon/tree/harpoon2) is great, but
why limit yourself to numbers? This fork adds support for binding files to
letters.

Numbers work well for that small, changing set of files you're frequenting for a
specific feature. But some files need consistent access across features, like
main, config files, build/run scripts, etc. Or maybe you like to bind lots of
files and have trouble remember if you put AbstractLegacyServiceFactory.java at
7 or 8.

Instead of giving yourself the burden of consistently assigning those stable
files to specific numbers across projects, assign main to 'm', flake to 'f',
config to 'c', etc, and reserve numbers for files that do change. Or ignore
numbers altogether and use letters for easier recall.

**Why not use marks at this point?**

Marks are fine, but lack some features. They are not persisted between sessions,
they are shared across all projects and jumping to a marks always goes to the
spot the mark was set, which can be annoying if you've started working someplace
else. Harpoon also has a nicer ui for interacting with saved files.

## Roadmap

- [x] Store entries using index instead of position
- [ ] Update quick menu to be compatible with indexes

## Setup

You can use the following configuration to install using Lazy and configure with
marks-like keybindings:

```lua
local function harpoon_keys()
    local keys = {}

    local function add_key(key)
        table.insert(keys, {
            "m" .. key,
            function()
                local list = require("harpoon"):list()
                local file = vim.fn.expand("%:p")
                local item = list.config.create_list_item(list.config, file)

                list:add(item, key)
                vim.notify("Harpooned " .. file .. " to key " .. key)
            end,
            desc = "Harpoon add " .. key,
        })

        table.insert(keys, {
            "'" .. key,
            function()
                local list = require("harpoon"):list()
                local item = list.items[key]

                if not item then
                    vim.notify("No file stored for key " .. key, vim.log.levels.INFO)
                    return
                end

                list:select(key)
            end,
            desc = "Harpoon go to " .. key,
        })
    end

    for i = 1, 9 do
        add_key(tostring(i))
    end

    for c = string.byte("a"), string.byte("z") do
        add_key(string.char(c))
    end

    return keys
end

return {
    "yaskell/harpoon",
    dependencies = { "nvim-lua/plenary.nvim" },

    lazy = true,
    keys = vim.list_extend(harpoon_keys(), {
        {
            "<leader>h",
            function()
                require("harpoon").ui:toggle_quick_menu(require("harpoon"):list())
            end,
            desc = "View Harpoon list",
        },
    }),

    config = function()
        require("harpoon"):setup()
    end,
}
```
