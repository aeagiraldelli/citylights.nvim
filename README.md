# citylights.nvim

A Neovim port of the beautiful [City Lights](https://citylights.xyz/) syntax
theme by [Yummygum](https://yummygum.com/), built with [Colorbuddy](https://github.com/tjdevries/colorbuddy.nvim).

<p align="center">
  <img src="https://github.com/aeagiraldelli/citylights.nvim/blob/main/screenshot/nvim-c-sample.png" alt="screenshot of sample C code.">
</p>

## Info

This is a project to fix the problems encountered when trying to use the City Lights theme in Neovim, by the author below:

- Project: City Lights
- Maintainer: Jordan Brauer <18744334+jordanbrauer@users.noreply.github.com>
- Repository: https://github.com/jordanbrauer/citylights.nvim
- License: CC BY-NC-ND 4.0
- Original: https://citylights.xyz/

## Installation

### With LazyVim

```vim
{
  "aeagiraldelli/citylights.nvim",
  dependencies = {
    "tjdevries/colorbuddy.vim"
  },
  config = function()
    require("colorbuddy").colorscheme("citylights")
  end
}
```

### With vim-plug

```vim
Plug 'tjdevries/colorbuddy.vim'
Plug 'aeagiraldelli/citylights.nvim'
```

and then run the install command

```vim
:PlugInstall
```

## Usage

Check out the original [repo](https://github.com/jordanbrauer/citylights.nvim)
