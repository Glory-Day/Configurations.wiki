<img align="right" src="https://github.com/Glory-Day/Configurations/wiki/resource/archlinux_logo.png" width="128" height="128"/>

# WSL2에서 Arch 리눅스를 설치하는 방법

<br>

## 설치 방법

윈도우 환경에서 WSL2를 사용해서 Arch 리눅스를 설치하려면 아래와 같다.

1. Powershell을 열고, Scoop를 사용해서 Arch 리눅스를 설치한다.
    
    ```powershell
    scoop bucket add extras
    scoop install archwsl
    ```

<br>

## 설정 방법

설치된 Arch 리눅스에 기본적인 설정 방법은 아래와 같다. 

1. Powershell열고, 설치한 Arch 리눅스를 실행한다.

    ```powershell
    arch.exe
    ```

2. Arch 리눅스에서 pacman을 사용하기 위해 업데이트를 한다.
   ```bash
   sudo pacman -Sy archlinux-keyring && sudo pacman -Syu
   ```

3. Arch 리눅스를 사용하기 위해 사용자를 등록한다.
   ```bash
   passwd                                              # 루트 비밀번호를 설정
   echo "%wheel ALL=(ALL) ALL" > /etc/sudoers.d/wheel  # "sudoers" 파일을 설정
   useradd -m -G wheel -s /bin/bash/ {username}        # 사용자 이름을 지정하고 등록
   passwd {username}                                   # 지정한 사용자의 비밀번호를 설정
   exit                                                # Arch 리눅스를 종료
   ```

4. Arch 리눅스에 앞에서 등록한 사용자를 기본 사용자로 등록한다.
    
    ```bash
    arch.exe config --default-user {username}
    ```