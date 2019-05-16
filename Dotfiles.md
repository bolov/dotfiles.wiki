Linux Dotfiles
=========================

Personal configuration files for Ubuntu.

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

**Table of contents**

- [Bash](#bash)
- [Vim](#vim)
- [Clang, YouCompleteMe](#clang-youcompleteme)
- [Git](#git)
- [Environment modules](#environment-modules)
- [ZSH](#zsh)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## All

### Linux

```bash
ln -sv ~/.dotfiles/shell/bash_profile ~/.bash_profile
ln -sv ~/.dotfiles/shell/profile ~/.profile
ln -sv ~/.dotfiles/shell/bashrc ~/.bashrc
ln -sv ~/.dotfiles/shell/inputrc ~/.inputrc

ln -sv ~/.dotfiles/others/tmux.conf ~/.tmux.conf

ln -sv ~/.dotfiles/vim/vimrc ~/.vimrc
mkdir -p ~/.vim/colors
ln -sv ~/.dotfiles/vim/colors/* ~/.vim/colors/

ln -sv ~/.dotfiles/git/gitconfig ~/.gitconfig
ln -sv ~/.dotfiles/ssh/config ~/.ssh/config
```

### Windows

from `C:\Users\<user>\AppData\Roaming\Code - Insiders\User`

```powershell
mklink keybindings.json C:\Users\<user>\.dotfiles\vscode\keybindings.json
mklink settings.json    C:\Users\<user>\.dotfiles\vscode\settings.json
```



Bash
----

- [profile-pk](../blob/master/profile-pk)
  - link: `~/.profile-pk`
  - ref by `~/.profile`. Add:

  ```
  [ -f "$HOME/.profile-pk" ] && source "$HOME/.profile-pk"
  ```

- [bash-pk](../blob/master/bash-pk)
  - link: `~/.bash-pk`
  - ref by: `~/.bashrc`. Add:

    ````
    [ -f ~/.bash-pk ] && source ~/.bash-pk
    ````

  - TODO: make `.bashrc.d`

- [inputrc](../blob/master/inputrc)

  - link: `~/.inputrc`

- [navigator.py](../blob/master/navigator.py)
  - link: `~/.navigator.py`
  - ref by: [bash-pk](bash-pk)
    (in function `nv` via local vars `navigator_py_*`)
  - TODO migrate to `.bashrc.d`

- [nv-completion](../blob/master/nv-completion)
  - link: `~/.bash-completion.d/nv-completion`
  - ref by: [bash-pk](bash-pk) (via `~/.bash-completion.d` folder)

- [grid-completion](../blob/master/grid-completion)
  - link: `~/.bash-completion.d/grid-completion`
  - ref by: [bash-pk](bash-pk) (via ~/.bash-completion.d folder)

Vim
---

- [vimrc](../blob/master/vimrc)

- [vimrc-linux-kernel](../blob/master/vimrc-linux-kernel)

- [mustang-bolov.vim](../blob/master/mustang-bolov.vim)

Clang, YouCompleteMe
--------------------

- [ycm_extra_conf.py](../blob/master/ycm_extra_conf.py)
  - link: `~/.vim/bundle/YouCompleteMe/ycm_extra_conf.py`
  - ref by: [vimrc](vimrc)

- [ycm_extra_conf_linux_kernel.py](../blob/master/ycm_extra_conf_linux_kernel.py)

- [ycm_extra_conf_cuda.py](../blob/master/ycm_extra_conf_cuda.py)

- [ycm-cuda-hack.h](../blob/master/ycm-cuda-hack.h)

- [clang-format](../blob/master/clang-format)

- [clang-format-linux-kernel](../blob/master/clang-format-linux-kernel)

Git
---

- [gitconfig](../blob/master/gitconfig)

Environment modules
-------------------

- [modulefiles/](../blob/master/modulefiles/)

ZSH
---

- [zshrc](../blob/master/zshrc)
