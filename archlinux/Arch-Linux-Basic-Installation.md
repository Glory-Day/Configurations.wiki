<img align="right" src="https://github.com/Glory-Day/Configurations/wiki/resource/archlinux_logo.png" width="128" height="128"/>

# Arch 리눅스의 기본 구성 설치

<br>

## git 설치

```bash
sudo pacman -S git
sudo pacman -Syu base-devel --needed
```

<br>

## gcc 설치

```bash
sudo pacman -S gcc
```

<br>

## NeoVim 설치

```bash
sudo pacman -S neovim
```

<br>

## Zsh 설치

기본 쉘을 zsh로 설정하기 위해 아래와 같이 진행한다.

```bash
sudo pacman -S zsh    # z shell 설치
chsh -s /user/bin/zsh # z shell을 기본 쉘로 설정한다.
reboot

# 태마 설정을 위해 oh-my-zsh를 설치한다.
sudo git clone https://aur.archlinux.org/oh-my-zsh-git.git
cd oh-my-zsh
makepkg -si
cp /usr/share/oh-my-zsh/zshrc ~/.zshrc

# powerlevel10k를 태마로 설정한다.
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git ${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes/powerlevel10k
nvim ~/.zshrc
```

NeoVim 에디터를 이용해서 zsh 태마를 설정한다.

```vim
ZSH_THEME="powerlevel10k/powerlevel10k"
```