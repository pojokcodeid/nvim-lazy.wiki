# Configurasi

- Struktur File <br>

```
  .
  ├── init.lua
  ├── lazy-lock.json
  ├── lua
  │   ├── custom
  │   │   ├── dashboard.lua
  │   │   ├── format_onsave.lua
  │   │   ├── lsp_installer.lua
  │   │   ├── null-ls.lua
  │   │   └── register_lsp.lua
  │   ├── default
  │   │   ├── autocommands.lua
  │   │   ├── init.lua
  │   │   ├── keymaps.lua
  │   │   ├── lazy.lua
  │   │   └── options.lua
  │   └── plugin
  │       ├── dapui.lua
  │       ├── init.lua
  │       └── lualine.lua
```

| Link                           | Keterangan                                                          |
|--------------------------------|---------------------------------------------------------------------|
| init.lua                       | (ini pintu masuk untuk config)                                      |
| lua/custom/dashborad.lua       | (ini digunkaan untuk custom dashboard)                              |
| lua/custom/format_onsave.lua   | (ini digunakan untuk setting ketika save mau di format atau tidak)  |
| lua/custom/lsp_installer.lua   | (ini digunakan untuk install LSP yang tidak  support mason)         |
| lua/custom/null-ls.lua         | (ini digunakan untuk registrasi formater dan linter)                |
| lua/custom/register_lsp.lua    | (ini untuk registrasi LSP yang tidak terbaca  langsung)             |
| lua/default/init.lua           | (pintu masuk acess config)                                          |
| lua/default/autocommands.lua   | (ini digunakan untuk custom autocommands)                           |
| lua/default/keymaps.lua        | (ini digunakan untuk custom key maps)                               |
| lua/default/lazy.lua           | (ini untuk plugin manager, jangan di ubah)                          |
| lua/default/options.lua        | (ini digunakan untuk overide default config nvim)                   |
| lua/plugin/\*                  | (ini digunakan untuk custom plugins, tambah dan override)           |

## KeyMap
- leader  = space bar
- n       = normal mode
- i       = insert mode 
- v       = visual mode
<table>
<tr>
  <td>Mode</td>
	<td>Key</td>
	<td>Keterangan</td>
</tr>
<tr>
  <td>n</td>
	<td>leader</td>
	<td>Membuka Wich Key</td>
</tr>
<tr>
  <td>n</td>
	<td>leader + /</td>
	<td>Comment String</td>
</tr>
<tr>
  <td>n</td>
	<td>leader + a</td>
	<td>Alpha dashboard</td>
</tr>
<tr>
  <td>n</td>
	<td>leader + b</td>
	<td>Buffer</td>
</tr>
<tr>
  <td>n</td>
	<td>leader + c</td>
	<td>Close Buffer</td>
</tr>
<tr>
  <td>n</td>
	<td>leader + e</td>
	<td>Exploler (Nvim Tree)</td>
</tr>
<tr>
  <td>n</td>
	<td>leader + e</td>
	<td>Exploler (Nvim Tree)</td>
</tr>
<tr>
  <td>n</td>
	<td>leader + F</td>
	<td>Pencarian Text</td>
</tr>
<tr>
  <td>n</td>
	<td>leader + f</td>
	<td>Pencarian File</td>
</tr>
<tr>
  <td>n</td>
	<td>leader + h</td>
	<td>Tidak ada hilight</td>
</tr>
<tr>
  <td>n</td>
	<td>leader + o</td>
	<td>Symbol Outline</td>
</tr>
<tr>
  <td>n</td>
	<td>leader + q</td>
	<td>Keluar Neovim</td>
</tr>
<tr>
  <td>n</td>
	<td>leader + w</td>
	<td>Simpan File</td>
</tr>
<tr>
  <td>n</td>
	<td>leader + g</td>
	<td>git</td>
</tr>
<tr>
  <td>n</td>
	<td>leader + l</td>
	<td>LSP</td>
</tr>
<tr>
  <td>n</td>
	<td>leader + p</td>
	<td>Plugin (Lazy)</td>
</tr>
<tr>
  <td>n</td>
	<td>leader + r</td>
	<td>Run Program</td>
</tr>
<tr>
  <td>n</td>
	<td>leader + s</td>
	<td>Pencarian</td>
</tr>
<tr>
  <td>n</td>
	<td>leader + t</td>
	<td>Terminal</td>
</tr>
<tr>
  <td>v</td>
	<td>leader + /</td>
	<td>Comment Blok String</td>
</tr>
</table>

## Config LSP

- Jalankan dengan commond mode

```
:MasonInstall html-lsp css-lsp typescript-language-server
```

- jika tidak terbaca lspnya tambahkan pada file lua/custom/register_lsp.lua
- Rujukan Lnguage Support <br>
  https://github.com/williamboman/mason.nvim/blob/main/PACKAGES.md

## Comfig Treesitter

- Jalankan Code Berikut pada command

```lua
:TSInstall html css javascript ..... dst
```

- Rujukan Language Support <br>
  https://github.com/nvim-treesitter/nvim-treesitter#supported-languages

## Ubah Dashboard

### Cari File lua/custom/dashboard.lua

- Edit Bagian ini

```lua
M.dashboard = {
	[[                               __                ]],
	[[  ___     ___    ___   __  __ /\_\    ___ ___    ]],
	[[ / _ `\  / __`\ / __`\/\ \/\ \\/\ \  / __` __`\  ]],
	[[/\ \/\ \/\  __//\ \_\ \ \ \_/ |\ \ \/\ \/\ \/\ \ ]],
	[[\ \_\ \_\ \____\ \____/\ \___/  \ \_\ \_\ \_\ \_\]],
	[[ \/_/\/_/\/____/\/___/  \/__/    \/_/\/_/\/_/\/_/]],
}

```
- Link Generate Dasboard
  https://patorjk.com/software/taag/

## Custom Null-ls
### cari file lua/custom/null-ls.lua
- tambahkan pada bagian berikut 
```lua
local m = {
	sources = {
		formatting.stylua, -- tambahkan di bawah sini
		diagnostics.flake8, -- tambahkan di bawah sini
	},
}
```
## Register LSP
### Cari file lua/custom/register_lsp.lua
- ini dilakukan jika LSP tidak terbaca 
```lua
local m = {
	lspreg = {
		"yamlls",
		"jdtls",
		"intelephense",
		"marksman",
		"csharp_ls",
		"clangd",
		"dartls",
		"kotlin_language_server",
		-- tambahkan di bawah sini setelah melakukan :masoninstall
	},
}
```
## Whichkey
### cari file lua/custom/whichkey.lua
-- file ini digunakan untuk registrasi key mapping 
```lua
["k"] = {
	name = "Example",
	k = { '<cmd>lua print("Testing")<cr>', "Example" },
},
```
## Format On Save
### cari file lua/custom/format_onsave.lua
- lakukan enable atau disable 
```lua
local M = {
	disable = 0, -- 0 ( format jalan)  1 (fromat off)
}
```
## Custom Autocommand
### cari file lua/default/autocommand.lua
- Lakukan config sesuai kebutuhan
## Cutom Default Option
### cari file lua/default/options.lua
```
-- custom oprion disini

vim.g.mapleader = " "
vim.g.maplocalleader = " "

local opt = vim.opt
opt.cmdheight = 0
```
## Custom Key Mapping
### cari file lua/dafault/keymaps.lua
```
-- custom key maps disini
local function map(mode, l, r, desc)
	vim.keymap.set(mode, l, r, { desc = desc })
end
-- ini adalah contoh
map("n", "]h", '<cmd>lua print("Testing")<cr>', "Testing Mapping")
```
## Custom Plugins
### cari file lua/plugin/*
- masukan semua plugin pada folder tersebut
- disable plugins
```
{ "folke/trouble.nvim", enabled = false }, -- ini untuk disable plugin
```
- tambah plugins
```
{"nvim-treesitter/nvim-treesitter"},
```
untuk panduan silahkan cek <br>
https://github.com/folke/lazy.nvim#Examples
## Custom-Snippets
### Cari File nvim/my-snippet/package.json
- tambahkan custom snippets pada bagian berikut
```json
"contributes": {
  "snippets": [
    {
      "language": "html",
      "path": "./html/snippets/javascript.json"
    },
    {
      "language": "html",
      "path": "./html/javascript/javascript.json"
    },
  ]
}
```