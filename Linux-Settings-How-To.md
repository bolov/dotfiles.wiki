*please scuzați romgleza*

<!-- omit in toc -->
Linux: Settings, How To
=======================

**Table of contents**

- [Install](#install)
    - [Clone](#clone)
    - [Create links](#create-links)
    - [Install packages](#install-packages)
    - [Fzf](#fzf)
    - [Vim](#vim)
    - [Powerline](#powerline)
- [Shortcuts](#shortcuts)
  - [Tmux](#tmux)
- [Ubuntu - system and settings](#ubuntu---system-and-settings)
  - [User config](#user-config)
    - [Create user](#create-user)
    - [Add user to sudoers](#add-user-to-sudoers)
    - [Allow dot in username](#allow-dot-in-username)
    - [Change hostname](#change-hostname)
  - [SSH](#ssh)
    - [Create ssh key pairs](#create-ssh-key-pairs)
    - [Allow password auth](#allow-password-auth)
    - [Restart the SSH service.](#restart-the-ssh-service)
    - [Copy key](#copy-key)
    - [Enable key auth](#enable-key-auth)
    - [Troubleshooting](#troubleshooting)
  - [System settings](#system-settings)
  - [Compiz](#compiz)
  - [Nvidia drivers](#nvidia-drivers)
  - [Package Management](#package-management)
    - [Install `.deb`](#install-deb)
    - [Info](#info)
  - [File system](#file-system)
    - [Mount partitions](#mount-partitions)
- [Windows Subsystem for Windows (WSL)](#windows-subsystem-for-windows-wsl)
  - [Change username](#change-username)
  - [Ubuntu](#ubuntu)
  - [Mounting FS](#mounting-fs)
    - [Mount network location](#mount-network-location)
  - [Restart WSL](#restart-wsl)
  - [Terminal](#terminal)
  - [ConEmu](#conemu)
    - [Settings](#settings)
  - [Gnome Terminal](#gnome-terminal)
    - [Instalation](#instalation)
    - [Add Terminal Here in explorer context menu](#add-terminal-here-in-explorer-context-menu)
    - [Themes](#themes)
  - [X Server and Copy-Paste](#x-server-and-copy-paste)
    - [X Server](#x-server)
    - [Clipboard](#clipboard)
      - [Vim](#vim-1)
    - [High DPI](#high-dpi)
    - [Troubleshooting](#troubleshooting-1)
  - [Chocolatey](#chocolatey)
- [Windows](#windows)
  - [Visual Studio Tools](#visual-studio-tools)
    - [Compilation](#compilation)
- [OS](#os)
  - [File paths terminology](#file-paths-terminology)
- [Applications](#applications)
  - [Shells & Bash](#shells--bash)
    - [Types of shells](#types-of-shells)
    - [Man bash](#man-bash)
    - [Examples](#examples)
    - [Config files](#config-files)
  - [Git](#git)
    - [git bash completion](#git-bash-completion)
    - [SSH keygen](#ssh-keygen)
  - [Git Cheat Sheet](#git-cheat-sheet)
    - [Remote](#remote)
      - [Show remote url](#show-remote-url)
      - [Rename](#rename)
      - [Add](#add)
    - [Submodules](#submodules)
      - [Starting](#starting)
      - [Clone a proj with submodules:](#clone-a-proj-with-submodules)
      - [Working on a project with submodules](#working-on-a-project-with-submodules)
        - [Pulling in Upstream Change](#pulling-in-upstream-change)
        - [Workin on a submodule](#workin-on-a-submodule)
        - [Publishing Submodule Changes](#publishing-submodule-changes)
    - [Rebase](#rebase)
      - [The Quick: git rebase](#the-quick-git-rebase)
      - [The Precise: git rebase --onto with 2 arguments](#the-precise-git-rebase---onto-with-2-arguments)
      - [The Surgeon: git rebase --onto with 3 arguments](#the-surgeon-git-rebase---onto-with-3-arguments)
      - [Example 1](#example-1)
      - [Example 2](#example-2)
      - [Example 3](#example-3)
    - [Workflow](#workflow)
      - [Debug & Fix branches. Rebasing](#debug--fix-branches-rebasing)
    - [Line Endings](#line-endings)
      - [To force normalization of eol](#to-force-normalization-of-eol)
  - [SVN](#svn)
  - [VIM](#vim-2)
    - [NVIM](#nvim)
    - [Plugins](#plugins)
      - [Vundle](#vundle)
        - [Local plugins with Vundle:](#local-plugins-with-vundle)
      - [clang complete](#clang-complete)
      - [Eclim](#eclim)
      - [buffkill](#buffkill)
      - [fzf](#fzf-1)
      - [YouCompleteMe](#youcompleteme)
      - [csope](#csope)
      - [ctags](#ctags)
      - [clang format](#clang-format)
  - [Apache Ant](#apache-ant)
    - [Install](#install-1)
  - [Chrome](#chrome)
  - [LastFM Scrobbler](#lastfm-scrobbler)
  - [ProjectM](#projectm)
  - [OSDLyrics](#osdlyrics)
  - [Music Brainz Picard](#music-brainz-picard)
  - [Cue Splitter](#cue-splitter)
  - [FZF](#fzf-2)
  - [OpenGL](#opengl)
  - [GCC](#gcc)
    - [Linking](#linking)
    - [Get gcc build options and default directories](#get-gcc-build-options-and-default-directories)
    - [Install from sources](#install-from-sources)
  - [LLVM and clang](#llvm-and-clang)
    - [Install from source](#install-from-source)
      - [Various](#various)
      - [Example install 3.7.1 final](#example-install-371-final)
      - [Extra: libclang Python bindings](#extra-libclang-python-bindings)
        - [manual pseudo-install](#manual-pseudo-install)
    - [Check instalation](#check-instalation)
    - [GNU vs LLVM C/C++ libraries](#gnu-vs-llvm-cc-libraries)
  - [gdb](#gdb)
  - [Environment Modules](#environment-modules)
    - [Install and first use](#install-and-first-use)
    - [Autocomplete bug:](#autocomplete-bug)
    - [Config](#config)
  - [BOOST (outdated)](#boost-outdated)
  - [ANTLR V3](#antlr-v3)
  - [Eclipse (outdated version & instructions)](#eclipse-outdated-version--instructions)
  - [Java libraries (outdated instructions)](#java-libraries-outdated-instructions)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

Install
=======

### Clone

```sh
git clone git@github.com:bolov/dotfiles.git ~/.dotfiles
```

### Create links

```sh
ln -sv ~/.dotfiles/shell/bash_profile ~/.bash_profile
ln -sv ~/.dotfiles/shell/profile ~/.profile
ln -sv ~/.dotfiles/shell/bashrc ~/.bashrc
ln -sv ~/.dotfiles/shell/inputrc ~/.inputrc

ln -sv ~/.dotfiles/others/tmux.conf ~/.tmux.conf

ln -sv ~/.dotfiles/powerline ~/.config/powerline

ln -sv ~/.dotfiles/vim/vimrc ~/.vimrc
mkdir -p ~/.vim/colors
ln -sv ~/.dotfiles/vim/colors/* ~/.vim/colors/
mkdir -p ~/.config/nvim
ln -sv ~/.dotfiles/vim/nvim_init.vim ~/.config/nvim/init.vim

ln -sv ~/.dotfiles/git/gitconfig ~/.gitconfig
ln -sv ~/.dotfiles/ssh/config ~/.ssh/config
```

### Install packages

```sh
sudo apt update
sudo apt install neovim python3-pip tree
```

### Fzf

```
git clone --depth 1 https://github.com/junegunn/fzf.git ~/.fzf
~/.fzf/install
```

### Vim

```sh
git clone https://github.com/VundleVim/Vundle.vim.git ~/.vim/bundle/Vundle.vim
```

In vim:

```
:PluginInstall
```

### Powerline

```
pip3 install powerline-status powerline-gitstatus
```

Shortcuts
=========================

Tmux
----

| Action                             | Key / Command                                                |
| ---------------------------------- | ------------------------------------------------------------ |
| Prefix                             | <kbd>CTRL</kbd><kbd>A</kbd>                                  |
| List shortcuts                     | `tmux list-keys`                                             |
| **Navigate**                       |                                                              |
| Previous/Next Session              | <kbd>ALT</kbd><kbd>SHIFT</kbd><kbd>K</kbd> /<kbd>J</kbd>     |
| Previous/Next Window               | <kbd>ALT</kbd><kbd>SHIFT</kbd><kbd>H</kbd> /<kbd>L</kbd>     |
| Navigate Pane                      | <kbd>Prefix</kbd><kbd>H</kbd>/<kbd>J</kbd>/<kbd>K</kbd>/<kbd>L</kbd> |
| Navigate Pane (with vim awareness) | <kbd>ALT</kbd><kbd>H</kbd>/<kbd>J</kbd>/<kbd>K</kbd>/<kbd>L</kbd> |
| Choose Session                     | <kbd>Prefix</kbd><kbd>S</kbd>                                |
| Choose Window                      | <kbd>Prefix</kbd><kbd>W</kbd>                                |
| Zoom Pane                          | <kbd>Prefix</kbd><kbd>Z</kbd>                                |
| **Manage**                         |                                                              |
| New window                         | <kbd>Prefix</kbd><kbd>C</kbd>                                |
| Split Pane Horizontally            | <kbd>Prefix</kbd><kbd>%</kbd>                                |
| Split Pane Vertically              | <kbd>Prefix</kbd><kbd>"</kbd>                                |
| Rename Session                     | <kbd>Prefix</kbd><kbd>$</kbd>                                |
| Rename Window                      | <kbd>Prefix</kbd><kbd>,</kbd>                                |
| Save Environment                   | <kbd>Prefix</kbd><kbd>CTRL</kbd><kbd>S</kbd>                 |
| Restore Environment                | <kbd>Prefix</kbd><kbd>CTRL</kbd><kbd>R</kbd>                 |



Ubuntu - system and settings
==========================

User config
-----------

### Create user

```sh
useradd mihail.balan
```

### Add user to sudoers

```
usermod -aG sudo mihail.balan
```


### Allow dot in username

Edit `/etc/adduser.conf`:

```
# check user and group names also against this regular expression.
#NAME_REGEX="^[a-z][-a-z0-9_]*\$"
NAME_REGEX='^[a-z][-a-z0-9_.]*$'
```
### Change hostname


SSH
----

### Create ssh key pairs

On client

```sh
ssh-keygen -t ecdsa -b 521
```

### Allow password auth

In server edit `/etc/ssh/sshd_config`

```
PasswordAuthentication yes
```

### Restart the SSH service.

```sh
sudo service ssh restart
```

### Copy key

```sh
ssh-copy-id -i ~/.ssh/key.pub user@host
```

### Enable key auth

In server edit `/etc/ssh/sshd_config`

```
PubkeyAuthentication yes
PasswordAuthentication no
```

Restart sshd server

### Troubleshooting

On client make sure keys have permissions:

```sh
chmod 600 key     #rw-------
chmod 644 key.pub #rw-r--r--
```

On server make sure `authorized_keys` has permission:

```
chmod 600 ~/.ssh/authorized_keys
```
System settings
---------------

 - Personal ►

    - Appearance ► Laucher Icon Size: `32`
    - Security & Privacy ► Search ► Incluse Online Search Results: `OFF`
    - Language Suport >> Keyboard Input Method: `None` (disable ibus)


Compiz
------

```sh
sudo apt-get install compizconfig-settings-manager compiz-plugins-extra
```

- General Options ► Display Settings ►

  - Outputs:

    ```
    1500x1080+0+0
    420x1080+1500+0
    ```

  - Key bindings: `Maximize, Unmaximize orMinimize`

  - Desktop Size

- OpenGL ► Texture Filtering: play with if not working

- Enhanced Zoom Desktop: `Disable`

- Ubuntu Unity Plugin ► Switcher: `Disable all key bindings`

- Desktop Cube: `Enable` (Disable Desktop Wall)

- Desktop Wall: `Disable`

- Expo ► Appearance ►
  - Viewport Distance [0.00]
  - Inactive Viewports ►
    - Brightness `60`
    - Saturation `80`
  - Reflection `ON`

- Rotate Cube `Enable` ► General ► Raise on rotate `ON`

- Viewport Switcher `Disable`

- Scale Addons `Enable` ► Appearance ► Window Title Display: `All Windows`

- Scale Window Title Filter: `OFF`

- Workspace Naming `Enable` (Enable Text)

- Application Switcher [ENABLE]

- Grid

- Scale ► Appearance ► Overlay Icon: `Emblem`


Nvidia drivers
--------------

```sh
sudo add-apt-repository -y ppa:xorg-edgers/ppa
```

Where `-y`: assume yes to all queries

***!! 2 versiuni de nvidia instalate simultan = KABOOM !!***


resize bug:

workaround:

- Compiz ► Resize Window ► General ► Default Resize Mode: `Rectangle`


Package Management
------------------

### Install `.deb`

```sh
sudo dpkg -i file.deb
```

if errors with unresolved dependencies:

```sh
sudo apt-get install -f
```

### Info

For remote package

```shell
# about remote package
apt-cache show PACKAGE
# about installed package
dpkg -s PACKAGE

# list installed
apt list --installed

# files installed
dpkg-query -L <package_name>

# files a .deb file will install
dpkg-deb -c <package_name.deb>
```

File system
-----------

### Mount partitions

dacă e montat (din Nautilus), see info:

```sh
mount
```

get uuid/label:

```sh
ls -al /dev/disk/by-uuid
ls -al /dev/disk/by-label
```


mount in `/media/<uuid> `(don't have udisks):

```sh
/usr/bin/udisks --mount /dev/disk/by-uuid/1313-F422
```

mount in `/media/user/<uuid>` (like nautilus):

```sh
udisksctl mount --block-device /dev/disk/by-uuid/<uuid>
```

automount on login:<br/>
from GUI: Startup Applications

# Windows Subsystem for Windows (WSL)

## Change username

```powershell
ubuntu config --default-user root
```

```shell
usermod -l <newname> -d /home/<newname> -m <oldname>
groupmod -n <newgroup> <oldgroup>
```

```powershell
ubuntu config --default-user <newname>
```

## Ubuntu

To start on current dir:

```bash
ubuntu run
```

## Mounting FS

Create and edit `/etc/wsl.conf`

```
[automount]
root = /
options= "dmask=002,metadata"
```

When mounting host fat32/ntfs fs:

* `dmask=002` mask the other write permissions on folders so that `ls` doesn't show a blue background for them
* `metadata` allows to change permissions `chmod`. Without it all files have the execute permission

More: <https://devblogs.microsoft.com/commandline/chmod-chown-wsl-improvements/>

### Mount network location

```bash
if mountpoint -q /mnt/mount_point ; then
    echo '/mnt/mount_point' already mounted
    exit 1
else
    # single quotes are important (for correct backslash)
    mount -t drvfs '\\server_name\share_name' /mnt/mount_point/ -o rw,noatime,uid=1000,dmask=2,metadata,case=off
fi
```

automatic mounting (not tested)

`/etc/fstab`

```
\\server_name\share_name /mnt/mount_point/ drvfs rw,noatime,uid=1000,dmask=2,metadata,case=off 0 0
```



## Restart WSL

Usually it restarts when all closing all windows

restart service `LxssManager`

## Terminal

The WSL windows terminal doesn't pass <kbd>CTRL-digit</kbd> shortcuts so they don't work in Vim.

To check sent keys (in linux):

```bash
showkey -a
od -c
```
Sometimes the terminal doesn't echo the characters inputted (but still executes the commands). [Shell does not show typed in commands](https://askubuntu.com/questions/171449/shell-does-not-show-typed-in-commands-reset-works-but-what-happened). In this case run

```bash
reset
```

Terminals tested:

| Terminal       | About   | Pro                 | Con                                                          |
| -------------- | ------- | ------------------- | ------------------------------------------------------------ |
| Cmder          |         |                     | is ConEmu plus other features (bash, readline related)       |
| ConEmu         |         | ctrl shortcuts work | mouse not working n vim, no true colors support on wsl (apparently wsl is at fault), messed up vim themes, vim scrolling messes up background color. On some machines/configurations slow to start |
| Terminus       | node.js | pretty              | slow to start                                                |
| FluentTerminal | UWP     | looks modern        | resize, `clear` doesn't work                                 |

## ConEmu

### Settings

* ► General
  * dis "Inject ConEmuHk.dll ..."
* ► Startup ► Tasks:

| task          | cmd          | Options                     |
| ------------- | ------------ | --------------------------- |
| {Ubuntu}      | `ubuntu`     | Default, Taskbar jump lists |
| {Ubuntu Here} | `ubuntu run` |                             |

* ► Startup ► Environment

  * Delete, disable everything

* Ubuntu Theme:

  <https://superuser.com/questions/497240/ubuntu-purple-terminal-colors-in-conemu>

  Color scheme Ubuntu exists. Do just the background part

* ► General ► Size & Pos

  * Dis "Long console output" or use a smaller value (e.g. `3000`). This fixes the bug of slow start ("starting root process")

* ► General ► Confirm

  * dis "When running process..."

* ► General ► Task bar:

  * en: "Always show TSA"

* ► General ► Update:

  * dis: Check on Startup
  * release type: stable

* ► Features ► Text cursor

  * Horizontal (as console)

* ► Integration

  * "ConEmu Here": task "{Ubuntu Here}"

* ► Keys ► Keyboard

  * dis: "Win+Numbers"

* ► Keys

  - Dis: keys with `Ctrl`,  `Shift+Insert`

  * `Shift+Insert` : "Paste clipboard contents"
  * dis `Win-N` (`Win+N` from autohotkey)

* ► Keys ► Paste

  * En: "Automatically remove newline when pasting single line"

## Gnome Terminal

The best of the best of the best

### Instalation

1. Install X Server (on windows). See [X Server and Copy-Paste](#X Server and Copy-Paste)

2. install dbus

   ```sh
   sudo apt install dbus-x11
   sudo systemd-machine-id-setup # this appear not not be needed. no ideea what it does
   ```

3. set display

   ```sh
   export DISPLAY=localhost:0
   # or
   export DISPLAY=:0
   ```

4. install gnome-terminal

   ```
   sudo apt install gnome-terminal
   ```

[Configuring a pretty and usable terminal emulator for WSL](<https://blog.ropnop.com/configuring-a-pretty-and-usable-terminal-emulator-for-wsl/>)

### Add Terminal Here in explorer context menu

For folder background (right-click on an empty space in a folder): `Computer\HKEY_CLASSES_ROOT\Directory\Background\shell`

For folder right-click: `Computer\HKEY_CLASSES_ROOT\Directory\Background\shell`

* add key `WSL Ubuntu Terminal`
  * `(Default)` value: `WSL Ubuntu Terminal`
  * `Icon` value: `<path-to-icon`
  * optional `Extended` value. If present, the menu appears only on <kbd>SHIFT-RightClick</kbd>
  * `command` key
    * `(Default)` value: `"<path>\wsl-start-x-app.exe" gnome-terminal`

### Themes

<https://github.com/Mayccoll/Gogh>

## X Server and Copy-Paste

### X Server

In Windows: Install [VcXSrv](https://sourceforge.net/projects/vcxsrv/)

In WSL: in `.bashrc`: `export DISPLAY=:0.0`

Start with `XLaunch`

### Clipboard

```bash
echo yolo | clip.exe
```

#### Vim

Check if vim was compiled with clipboard

```bash
vim --version | grep clipboard
// should should +clipboard, not -clipboard
```

If not, check which vim is installed

```bash
sudo apt list --installed | grep vim
```

And uninstall them (default is `vim-tiny` and `vim` which don't have clipboard)

```bash
sudo apt install vim-gnome
```

<https://superuser.com/questions/1291425/windows-subsystem-linux-make-vim-use-the-clipboard>

### High DPI

`GDK_SCALE` - scale for all windows

`GDK_DPI_SCALE` floating point for text (only) for dpi aware apps

<https://superuser.com/questions/1370361/blurry-fonts-on-using-windows-default-scaling-with-wsl-gui-applications-hidpi>

<https://developer.gnome.org/gtk3/stable/gtk-x11.html>

### Troubleshooting

- error `# Couldn't connect to accessibility bus: Failed to connect to socket /tmp/dbus-JlcoEvenWP: Connection refused`

  ```sh
  export NO_AT_BRIDGE=1
  ```

- setting that helps with latency and speed of X-Server. Apparently it's not needed for nvidia drivers.

  ```shell
  export LIBGL_ALWAYS_INDIRECT=1
  ```

[Ubuntu 18.04, DBUS Fix Instructions with Troubleshooting](<https://www.reddit.com/r/bashonubuntuonwindows/comments/9lpc0o/ubuntu_1804_dbus_fix_instructions_with/>)

[X applications warn “Couldn't connect to accessibility bus:” on stderr](https://unix.stackexchange.com/questions/230238/x-applications-warn-couldnt-connect-to-accessibility-bus-on-stderr)

## Chocolatey

```
choco install ^
:: media ^
	vlc
	serviio
	utorrent
	qbittorrent
	firefox
	opera
	skype

	mp3tag
	mkvtoolnix
	mediainfo
	imgburn
	libreoffice-fresh
	gimp

:: superuser ^
	f.lux

	autohotkey
	ds4windows
	ultrasearch
	bulkrenameutility
	greenshot
	7zip

	treesizefree
	windirstat
	sysinternals
	procexp
	openhardwaremonitor
	speccy
	cpu-z
	gpu-z
	speedfan

	gnucash

:: dev ^
	notepadplusplus
	typora
	atom
	vscode

	conemu
	vcxsrv

	git
	git-lfs
	:: cygwin

	virtualbox
	teamviewer
	winscp
	putty

	filezilla
	filezilla.server

	innosetup

	wireshark

:: programming
	nodejs
	python2
	python3
	jre8
	jdk8

```



# Windows

## Visual Studio Tools

The work only from Developer Command Prompt for VS

To make them work in a normal prompt: put this at the top of the `.bat` file or execute in the `cmd` console:

```
call  "C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\Common7\Tools\VsDevCmd.bat"
```

### Compilation

```powershell
devenv <file.sln> /Build "Release|x64" /Project <name-of-project>
```

OS
==

File paths terminology
----------------------


http://stackoverflow.com/q/2235173

| Name                    | /home/pk/foo.src        | /home/pk/dir/       |
| ----------------------- | ----------------------- | ------------------- |
| path                    | **/home/pk/foo.src**    | **/home/pk/dir**    |
| file path               | **/home/pk/foo.src**    | -                   |
| directory               | -                       | **/home/pk/dir**    |
| dirname<sup>Unix</sup>  | <b>/home/pk/</b>foo.src | <b>/home/pk/</b>dir |
| basename<sup>Unix</sup> | /home/pk/**foo.src**    | /home/pk/**dir**    |
| filename                | /home/pk/**foo.src**    | -                   |
| stem <sup>*Boost*</sup> | /home/pk/**foo**.src    | -                   |
| extension               | /home/pk/foo<b>.src</b> | -                   |


Applications
============

Shells & Bash
----

### Types of shells

+ login shell

  When you *login* (type username and password) via console, either locally, or remotely via ssh

  `.bash_profile` / `.profile` is executed

+ non-login shell

  if you’ve already logged into your machine and open a new shell

  `.bashrc` is executed if interactive

* interactive

  commands are run with user-interaction from keyboard. E.g. the shell can prompt the user to enter input

* non-interactive

  the shell is probably run from an automated process so it can't assume if can request input or that someone will see the output.

You can detect if you are in an interactive or non-interactive shell with

```bash
[[ $- == *i* ]] && echo 'Interactive' || echo 'not-interactive'
```

To detect if you are in a login shell or not you have to use the `shopt` command.

```bash
shopt -q login_shell && echo 'login' || echo 'not-login'
# or
shopt | grep login_shell
```

[Different shell types: interactive, non-interactive, login](https://www.vanimpe.eu/2014/01/18/different-shell-types-interactive-non-interactive-login/)

[What is the difference between interactive shells, login shells, non-login shell and their use cases?](https://unix.stackexchange.com/questions/50665/what-is-the-difference-between-interactive-shells-login-shells-non-login-shell)

### Man bash

From man

- `bash_profile` if login
- `bash_rc` if interactive non-login

| login     | interactive     | files          |
| --------- | --------------- | -------------- |
| login     | interactive     | `bash_profile` |
| login     | non-interactive | `bash_profile` |
| non-login | interactive     | `bashrc`       |
| non-login | non-interactive |                |

### Examples

| command                                          | login     | interactive     | files           |
| ------------------------------------------------ | --------- | --------------- | --------------- |
| system start                                     | login     | interactive     | `.bash_profile` |
| `ssh user@machine`                               | login     | interactive     | `.bash_profile` |
| `ssh user@machine "command"`                     | non-login | non-interactive | `bashrc`        |
| `scp`                                            | non-login | non-interactive | `bashrc`        |
| `ubuntu` (from cmd)                              | login     | interactive     | `bash_profile`  |
| `bash` (while in interactive bash)               | non-login | interactive     | `bashrc`        |
| `bash -c "command"` (while in interactive bash)  | non-login | non-interactive | -               |
| `bash -ic "command"` (while in interactive bash) | non-login | interactive     | `bashrc`        |
| `bash -lc "command"` (while in interactive bash) | login     | non-interactive | `bash_profile`  |

### Config files

 - `~/.bash_profile` should be super-simple and just load `.profile` and
    `.bashrc` (in that order)
 - `~/.profile` has the stuff NOT specifically
    related to bash, such as environment variables (`PATH` and friends)
 - `~/.bashrc` has anything you'd want at an interactive command line.
    Command prompt, `EDITOR` variable, bash aliases for my use

* `~/.inputrc` :

  > Settings that are in the `.inputrc` file affect all programs that use the [GNU readline library](https://tiswww.case.edu/php/chet/readline/rltop.html), not just `bash`.
  >
  > GNU Readline is described as:
  >
  > > ... A set of functions for use by applications that allow users to edit command lines as they are typed in

[`.bash_profile` vs `.bashrc`](<http://www.joshstaiger.org/archives/2005/07/bash_profile_vs.html>)

[Differences between `.profile` `.bash_profile` and `.bashrc`](https://serverfault.com/questions/261802/what-are-the-functional-differences-between-profile-bash-profile-and-bashrc)

[Difference between `.bashrc` and `.inputrc`](https://unix.stackexchange.com/questions/424471/whats-the-difference-between-bashrc-and-inputrc)


Git
---

### git bash completion

http://git-scm.com/book/en/v1/Git-Basics-Tips-and-Tricks

https://github.com/git/git/blob/master/contrib/completion/git-completion.bash

### SSH keygen

https://docs.github.com/es/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent#generating-a-new-ssh-key

```
ssh-keygen -t ed25519 -C "your_email@example.com machine"

// legacy:
ssh-keygen -t rsa -b 4096 -C "mail machine"
```

Git Cheat Sheet
---------------

### Remote

#### Show remote url

```sh
git config --get remote.origin.url
git remote show origin
git remote -v
git ls-remote --get-url origin
```

#### Rename

```sh
git remote rename old-name new-name
```

#### Add

```sh
git remote add name url
```

### Submodules

https://git-scm.com/book/en/v2/Git-Tools-Submodules

#### Starting

```sh
git submodule add link [name]
git diff --submodule
```

#### Clone a proj with submodules:

```sh
git clone link
git submodule init
git submodule update
```

or

```sh
git clone --recursive link
```

#### Working on a project with submodules

##### Pulling in Upstream Change

```sh
cd submodule-dir
git fetch
git merge origin/master
```

or

```sh
git submodule update --remote SubmoduleName
```

##### Workin on a submodule


```sh
cd submodule-dir
git checkout master
git submodule update --remote [--merge | --rebase]
```

##### Publishing Submodule Changes

```sh
git push --recursive-submodules=[check | on-demand]
```

### Rebase

```sh
git rebase [--onto <newbase>] <upstream> [<branch>]
```

```
git rebase --onto <newparent> <oldparent> <until>
```

#### The Quick: git rebase

```
         Before                           After
    A---B---C---F---G (branch)        A---B---C---F---G (branch)
             \                                         \
              D---E (HEAD)                              D---E (HEAD)
```

```shell
git rebase branch
```

Meaning: rebase current branch on top of the latest commit from `<branch>` that is not from `HEAD`

Take `D` - the first commit after the branching point and and *rebase it* (i.e. *change its parent*)  on G

#### The Precise: git rebase --onto with 2 arguments

```
         Before                           After
    A---B---C---F---G (branch)        A---B---C---F---G (branch)
             \                                     \
              D---E---H---I (HEAD)                  E---H---I (HEAD)
```

```shell
git rebase --onto F D
```

Meaning:  *change the parent* of `E` from `D` to `F`

```shell
git rebase --onto <newparent> <oldparent>
```

Other example

````
          Before                       After
    A---B---C---E---F (HEAD)        A---B---F (HEAD)
````

```shell
git rebase --onto B E
```

or rebase `HEAD` on top of `B` where the old parent was `E`.

#### The Surgeon: git rebase --onto with 3 arguments

```
         Before                                     After
    A---B---C---F---G (branch)                A---B---C---F---G (branch)
             \                                             \
              D---E---H---I (HEAD)                          E---H (HEAD)
```

```shell
git rebase --onto F D H
```

Rebase the range of commits whose parent is `D` up to `H` on top of `F`.

```shell
git rebase --onto <newparent> <oldparent> <until>
```

#### Example 1


```
      A---B---C topic
     /
D---E---F---G master
```

```sh
git rebase master          # need to be on topic
git rebase master topic    # does a `checkout topic` first
```

```
              A'--B'--C' topic
             /
D---E---F---G master
```

#### Example 2

```
o---o---o---o---o  master
     \
      o---o---o---o---o  next
                       \
                        o---o---o  topic
```

```sh
git rebase --onto master next topic
```

```
o---o---o---o---o  master
    |            \
    |             o'--o'--o'  topic
     \
      o---o---o---o---o  next
```

#### Example 3

```
                            H---I---J topicB
                           /
                  E---F---G  topicA
                 /
    A---B---C---D  master
```

```shell
git rebase --onto master topicA topicB
```

```
                 H'--I'--J'  topicB
                /
                | E---F---G  topicA
                |/
    A---B---C---D  master
```



### Workflow

#### Debug & Fix branches. Rebasing

```
M1---M2  master
     \
      D1---D2---D3  debug
                 \
                  F1---F2---F3  fix
```

```sh
git rebase --onto master debug fix
```

```
M1---M2  master
     | \
     |  F1'---F2'---F3' fix
      \
       D1---D2---D3  debug
```

```sh
git checkout master
git merge --ff-only fix
git branch -D fix
```

```
M1---M2---F1'---F2'---F3' master
      \
       D1---D2---D3  debug
```

```sh
git rebase master debug
```

```
M1---M2---F1'---F2'---F3' master
                       \
                        D1'---D2'---D3'  debug
```

### Line Endings

`.gitattributes`

```
* text=auto eol=lf
```

#### To force normalization of eol

**Make sure working tree is clean!**

Some ways to do it. Some seem to not work

* recommended, but seems to not work for me

  ```sh
  git add --renormalize .  # Update index with renormalized files
  git status               # Show the files that will be normalized
  git commit -m "Introduce end-of-line normalization"
  ```

* ```
  git add --renormalize .  # Update index with renormalized files
  git status               # Show the files that will be normalized
  git commit -m "Introduce end-of-line normalization"
  ```

* this worked for me:

  ```
  git read-tree --empty   # Clean index, force re-scan of working directory
  git add .
  git status        # Show files that will be normalized
  git commit -m "Introduce end-of-line normalization"
  ```

#### Update in working directory

**Make sure working tree is clean!**

```sh
git rm --cached -r .
git reset --hard
```



SVN
---

Branches, tags and HEAD look apparently like folders:

```sh
> svn list http://llvm.org/svn/llvm-project/llvm/

branches/
tags/
trunk/
```

Checkout

```sh
svn checkout <url>
svn checkout <url>/trunk
```

list files / tags / branches

```sh
svn list <url> [--verbose]
snv list <url>/tags/
snv list <url>/branches/
```

VIM
----

### NVIM

```
:help nvim-from-vim
```

### Plugins

#### Vundle

<https://github.com/VundleVim/Vundle.vim>

```sh
git clone https://github.com/VundleVim/Vundle.vim.git ~/.vim/bundle/Vundle.vim
```

##### Local plugins with Vundle:

  - put in folder `~/opt/vim-plugins/`
  - script file needs to be in folder plugin
  - `git init && git add . && git commit`

e.g.:

```
~/opt/vim-plugins/buffkill/plugin/buffkill.vim
                          /.git/
```

in vundle:
```
Plugin 'file:///home/pk/opt/vim-plugins/bufkill'
```

#### clang complete

Install libclang:

```sh
sudo apt-get install libclang.so.1
sudo ln -s libclang.so.1 libclang.so
```

#### Eclim


Eclimd not installed in `/opt/eclipse` (as in instalation guide).<br>
Găsit în:<br>
`/home/pk/.eclipse/org.eclipse.platform_4.4.1_1473617060_linux_gtk_x86_64/eclimd`

Autostart on login:

`~/.config/autostart`
`.desktop` file to eclimd (cu gnome-desktop-item-edit)
(app, nu app in terminal)


#### buffkill

http://www.vim.org/scripts/script.php?script_id=1147 vundle nu poate de aici

https://github.com/vim-scripts/bufkill.vim e o clona (merge cu vundle) dar nu are ultima versiune (v 1.11) - e nevoie pentru disable mappings

făcut local (see Local plugins with Vundle)


#### fzf

See FZF as standalone

#### YouCompleteMe

prerequisites:

```sh
sudo apt-get install build-essential cmake python-dev
```

Compile:

```sh
cd ~/.vim/bundle/YouCompleteMe/
./install.sh --clang-completer
```

config file:

`~/.vim/bundle/YouCompleteMe/.ycm_extra_conf.py`


#### csope

Coming soon

#### ctags

Coming soon

#### clang format

Coming soon

Apache Ant
----------

### Install

```sh
sudo apt-get install ant
```


Chrome
------

http://www.ubuntuupdates.org/ppa/google_chrome

```sh
wget -q -O - https://dl-ssl.google.com/linux/linux_signing_key.pub | sudo apt-key add -
sudo sh -c 'echo "deb http://dl.google.com/linux/chrome/deb/ stable main" >> /etc/apt/sources.list.d/google.list'
```

LastFM Scrobbler
----------------

http://apt.last.fm/

```sh
wget -q http://apt.last.fm/last.fm.repo.gpg -O- | sudo apt-key add -
```

  `/etc/apt/sources.list`  add:

```sh
deb http://apt.last.fm/debian stable main
```


```sh
sudo apt-get update
sudo apt-get install lastfm-scrobbler
```


ProjectM
--------


Milkdrop like visualization

  from software: projectM PulseAudio

  config:

`.projectM/config.inp`


OSDLyrics
---------

https://code.google.com/p/osd-lyrics/


Music Brainz Picard
-------------------

Music tagger


```sh
sudo add-apt-repository ppa:musicbrainz-developers/stable
```


Cue Splitter
------------

http://askubuntu.com/questions/521388/native-flac-cue-splitter

```sh
sudo apt-get install cuetools shntool
```

```sh
cuebreakpoints cue_file | shnsplit -o flac audio_flac_file

cuetag CUE_FILE split-track*.flac
```

--- Not tested

If error

> shnsplit: error: m:ss.ff format can only be used with CD-quality files

```sh
cuebreakpoints cue_file | sed s/$/0/ | shnsplit -o flac audio_flac_file>
```


FZF
---

https://github.com/junegunn/fzf

Install:

```sh
git clone --depth 1 https://github.com/junegunn/fzf.git fzf
./fzf/install
```

`[ -f ~/.fzf.bash ] && source ~/.fzf.bash` must be loaded after bash_completion.
So we can't have it in `shell/pk`.

Leave it in `~/.bashrc` as last instruction

`find` bug: infinte loop on symlinks.

Something inside `dosdevices` folders makes find run an infite loop when
executing with `-L` (follow symlinks). Fzf uses `-L` for autocomplete (`**`)

```sh
./.config/teamviewer10/dosdevices
./.local/share/wineprefixes/autohotkey/dosdevices
./.wine/dosdevices
```

Fix:

```sh
fzf/shell/completion.bash
```

add

```sh
-name dosdevices -prune -o
```

Before:


```sh
_fzf_path_completion() {
  __fzf_generic_path_completion \
    "-name .git -prune -o -name .svn -prune -o ( -type d -o -type f -o -type l )" \
    "-m" "" "$@"
}

_fzf_file_completion() {
  __fzf_generic_path_completion \
    "-name .git -prune -o -name .svn -prune -o ( -type f -o -type l )" \
    "-m" "" "$@"
}

_fzf_dir_completion() {
  __fzf_generic_path_completion \
    "-name .git -prune -o -name .svn -prune -o -type d" \
    "" "/" "$@"
}
```

After:

```sh
_fzf_path_completion() {
  __fzf_generic_path_completion \
    "-name dosdevices -prune -o -name .git -prune -o -name .svn -prune -o ( -type d -o -type f -o -type l )" \
    "-m" "" "$@"
}

_fzf_file_completion() {
  __fzf_generic_path_completion \
    "-name dosdevices -prune -o -name .git -prune -o -name .svn -prune -o ( -type f -o -type l )" \
    "-m" "" "$@"
}

_fzf_dir_completion() {
  __fzf_generic_path_completion \
    "-name dosdevices -prune -o -name .git -prune -o -name .svn -prune -o -type d" \
    "" "/" "$@"
}
```



OpenGL
------

```sh
sudo apt-get install freeglut3-dev
sudo apt-get install mesa-utils
```

GCC
---

### Linking

- `-L<path>`
- ex pt: `libboost_system.a` (`.so`):
  - static/dinamic (cred că alege el)
    - `-lboost_system`
  - static
    - `-l:libboost_system.a`
- contează ordinea: A depinde de B -> A înainte de B

### Get gcc build options and default directories

http://stackoverflow.com/questions/4980819/what-are-the-gcc-default-include-directories

```sh
gcc -xc++ -E -v -
```

### Install from sources

https://gcc.gnu.org/wiki/InstallingGCC
https://gcc.gnu.org/install/index.html

Prequisites:

```sh
sudo apt-get install libgmp-dev libmpfr-dev libmpc-dev
```

LLVM and clang
------------

### Install from source

http://llvm.org/docs/GettingStarted.html<br/>
http://llvm.org/docs/CMake.html

```
http://llvm.org/svn/llvm-project/llvm/
```

Latest is `trunk`

For a specific version checkout `tags/RELEASE_XXX/final`

#### Various

Targets supported:

Aparently:

`src/CMakeLists.txt:177`

```cmake
set(LLVM_ALL_TARGETS
  AArch64
  AMDGPU
  ARM
  BPF
  CppBackend
  Hexagon
  Mips
  MSP430
  NVPTX
  PowerPC
  Sparc
  SystemZ
  X86
  XCore
  )
```

If you run cmake with target all, all the targets will be listed


#### Example install 3.7.1 final

```sh
cd ~/opt/llvm
mkcd 3.7.1-final
svn checkout http://llvm.org/svn/llvm-project/llvm/tags/RELEASE_371/final src
cd src/tools
svn checkout http://llvm.org/svn/llvm-project/cfe/tags/RELEASE_371/final clang

cd ~/opt/llvm/3.7.1-final
mkcd build

cmake -G "Unix Makefiles" \
  -DCMAKE_INSTALL_PREFIX=/home/pk/opt/llvm/3.7.1-final/install-release/ \
  -DCMAKE_BUILD_TYPE=Release \
  -DLLVM_TARGETS_TO_BUILD="X86" \
  -- ../src

# free RAM!

make -j9
# ~23 min

make install
```

Note: `mkcd` = `mkdir` + `cd`

#### Extra: libclang Python bindings

found in

```sh
src/tools/clang/bindings/python
```

Are not installed in any way by building.

##### manual pseudo-install

```sh
cd ~/opt/llvm/<version>
mkdir -P <install>/other/libclang-python-bindings
cp -r src/tools/clang/bindings/python/clang <install>/other/libclang-python-bindings
```

add to `PYTHONPATH` (in llvm module maybe)

```sh
/home/pk/opt/llvm/3.7.1-final/install-release/other/libclang-python-bindings
```

### Check instalation

Compile flags? Include paths:

```sh
clang -E -x c++ -v  -  < /dev/null
```

Libraries:

```sh
ldd <executable>
objdump -p <executable> | grepi "needed"
```

### GNU vs LLVM C/C++ libraries

| Project       | C     | C++        |
|---------------|-------|------------|
| GNU (gcc)     | libc  | libstdc++  |
| LLVM (clang)  | ?     | libc++     |


gdb
---

pretty print stl (vectors)

de investigat cum am făcut: `~/.gdbinit`


Environment Modules
-------------------

### Install and first use

http://askubuntu.com/a/533636/255053

```sh
sudo apt-get install environment-modules
add.modules
```

in `.bashrc`: (lines added by `add.modules` and the beginning of the file)<br>
comment the first and uncomment the second. This should be the result:


```sh
#module() { eval `/usr/Modules/$MODULE_VERSION/bin/modulecmd $modules_shell $*`; }
module() { eval `/usr/bin/modulecmd $modules_shell $*`; }
```

```sh
source ~/.profile && source ~/.bashrc
```


### Autocomplete bug:

```sh
/etc/bash_completion.d/modules
```

wrong modulecmd path:

change (first with second)

```sh
/usr/share/modules/3.2.10/bin/modulecmd bash -t avail 2>&1 | sed '
/usr/bin/modulecmd bash -t avail 2>&1 | sed '
```

### Config

configs in `.profile` (e.g. `module use path, module load ...`).<br>
`modulerc` or whatnot: executed at each command


BOOST (outdated)
-----

- instalat in /usr/local/boost-1.56.0
- (atentie la dezarhivat) owner si group sa fie pk
- symlink boost -> boost-1.56.0
- export BOOST_ROOT=/usr/local/boost
- am dat ./bootstrap.sh fara niciun arg si a put totul in stage
- mutat in lib/x64
- adaugat path la linker (fară dă eroare la executabilele linkate dinamic):
  - creat fișier: (numele nu contează):
    /etc/ld.so.conf.d/libboost.conf
  - scris în el (nu merge cu $BOOST_ROOT)
    /usr/local/boost/lib/x64



ANTLR V3
--------

ANTLR v3.5.1 (from ANTRLworks 1.5.1) doesn’t work: broken java files (throws)

downloaded and copied into

```sh
/usr/lib/antl.v3
```

```sh
export CLASSPATH=/usr/lib/antlr.3/antlrworks-1.4.3.jar:$CLASSPATH
alias antlr-works='java -jar /usr/lib/antlr.3/antlrworks-1.4.3.jar'
```


Eclipse (outdated version & instructions)
-------

- unziped to /opt/Eclipse/
- created .Desktop file (app description for it);
  moved to `/home/pk/.local/share/applications/` to add it to the dash


Java libraries (outdated instructions)
--------------

Apache POI

- unziped to /usr/lib/apache-poi/

[#X Server and Copy-Paste]: