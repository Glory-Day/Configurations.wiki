# allowrevins
#### 타입
`boolean` (기본적으로 `off`로 설정됨)
#### 범위
`global`
#### 설명
삽입 및 명령 모드에서 `CTRL-_` 명령어를 허용한다. `SHIFT-_` 명령어 대신에 `CTRL-_` 명령어를 실수로 입력한 사용자가 역삽입 모드로 전환되어 다른 모드로 전환을 못하는 상황을 방지하기 위해 이 기능은 기본적으로 해제되어있다. 자세한 설명은 [revins](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-Korean-R#revins) 명령어를 참조.

<br>

# ambiwidth
#### 타입
`string` (기본적으로 `"single"`로 설정됨)
#### 범위
`global`
#### 설명
인코딩이나 글꼴에 따라 전각/반각 여부가 달라지는 문자(유로, 등록 기호, 저작권 기호, 그리스 문자, 키릴 문자)의 너비를 설정한다.
	
현재 사용 가능한 설정 값으로 두 가지가 아래와 같이 있다.

|Value|Effect|
|:---:|:---|
|`"single"`|US-ASCII의 문자와 동일한 너비를 사용한다. (반각으로 표현)|
|`"double"`|ASCII 문자 너비의 두 배를 사용한다. (전각으로 표현)|
	
[listchars](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-Korean-L#listchars) 또는 [fillchars](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-Korean-F#fillchars)에 전각 문자가 포함된 경우 `"double"`로 설정할 수 없다. 이러한 문제는 `setcellwidths()` 호출로 인해 발생할 수도 있다.

`setcellwidths()`로 지정된 문자로 인해 설정 값이 재설정된다.

글리프(글꼴 파일에서의 문자)의 너비는 기존의 CJK 인코딩에서 사용하는 옥텟(8비트)의 수에 따라 결정된다. CJK 인코딩에서 유로, 등록 기호, 그리스/키릴 문자는 두 개의 옥텟으로 표시되므로 해당 글꼴은 전각 문자로 표시된다. 이것은 텍스트 파일에서 표를 만드는 데 사용되는 일부 괘선 문자에도 해당된다. 따라서 GUI Vim에 CJK 글꼴을 사용하거나 Vim이 CJK 글꼴을 사용하는 터미널(에뮬레이터) 내에서 실행되는 경우(또는 Vim이 `-cjkwidth` 옵션으로 호출되는 xterm 내부에서 실행되는 경우) 해당 옵션은 Vim이 인식하는 너비와 CJK 글꼴의 글리프 너비를 일치하도록 `"double"`로 설정해야 한다. 만약에 시스템 로케일이 CJK 로케일 중 하나로 설정된 경우에는 CJK MS-Windows에서 `"double"`로 설정해야 할 수도 있다.

<br>

# arabic
#### 타입
`boolean` (기본적으로 `off`로 설정됨)
#### 범위
`local to window`
#### 설정
아랍어 텍스트 편집을 시작하도록 설정하는 옵션이다.
	
이 옵션을 설정하려면 아래와 같이 설정한다.
+ [termbidi](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-Korean-T#termbidi) 옵션이 설정되지 않은 경우에는 [rightleft](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-Korean-R#rightleft) 옵션을 설정한다.
+ [termbidi](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-Korean-T#termbidi) 옵션이 설정되지 않은 경우에는 [arabicshape](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-Korean-A#arabicshape) 옵션을 설정한다.
+ [keymap](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-Korean-K#keymap) 옵션을 [arabic](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-Korean-A#arabic)으로 설정한다. 삽입 모드에서 영어와 아랍어 [keymap](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-Korean-K#keymap) 설정을 `CTRL-^`으로 전환이 가능하다.
+ [delcombine](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-Korean-D#delcombine) 옵션을 설정한다.
	
이 옵션을 재설정하려면 아래와 같이 설정한다.
+ [rightleft](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-Korean-R#rightleft) 옵션을 재설정한다.
+ 값을 변경하지 않고 [keymap](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-Korean-K#keymap)을 비활성화한다. [arabicshape](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-Korean-A#arabicshape) 및 [delcombine](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-Korean-D#delcombine) 옵션은 재설정되지 않는다(`global` 옵션이다).

<br>

# arabicshape
#### 타입
`boolean` (기본적으로 `on`으로 설정됨)
#### 범위
`global`
#### 설명
옵션이 활성화되고, [termbidi](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-Korean-T#termbidi) 옵션이 비활성화이면 아랍어 표시에 필요한 시각적 문자 수정이 적용됩니다. 쉐이핑은 기본적으로 활성화됩니다.

이 용어는 다음을 포함하는 광범위한 용어이다
1. 단어 내의 위치(초기, 중간, 최종 및 독립 실행형)에 따라 문자가 변경/변형되는 것
2. 문자 작성 기능 활성화
3. 일부 문자의 필수 조합 활성화

비활성화하면 각 문자의 실제 독립 실행형 형식이 표시된다.

<br>

# autochdir
#### 타입
`boolean` (기본적으로 `off`로 설정됨)
#### 범위
`global`
#### 설명
이 옵션을 활성화하면 파일을 열거나, 버퍼를 전환하거나, 버퍼를 삭제하거나 또는 창을 열거나 닫을 때마다 Vim의 현재 작업 디렉토리를 열려 있거나 선택한 파일이 들어 있는 디렉터리로 변경된다. 버퍼에 이름이 없으면 디렉터리도 없으므로 현재 디렉터리로 이동할 때 변경되지 않는다.

<br>

# autoindent
#### 타입
`boolean` (기본적으로 `on`으로 설정됨)
#### 범위
`local to buffer`
#### 설명
새로운 줄을 시작할 때(삽입 모드에서 `CR`을 입력하거나 `o` 또는 `O` 명령을 사용할 때) 현재 줄에서 들여쓰기를 복사한다. 새로운 줄에 `BS`나 `CTRL-D` 외에는 아무것도 입력하지 않고 `Esc`, `CTRL-O` 또는 `CR`을 입력하면 들여쓰기가 다시 삭제된다. `I` 플래그가 [cpopions](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-Korean-C#cpopions)에 포함되지 않는 한 커서를 다른 행으로 이동해도 동일한 효과가 있다.

[autoindent](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-Korean-A#autoindent) 옵션이 활성화된 경우 형식 지정(`gq` 명령을 사용하거나 삽입 모드에서 '텍스트 너비'에 도달할 때)은 첫 번째 줄의 들여쓰기를 사용한다.
	
[smartindent](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-Korean-S#smartindent) 또는 [cindent](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-Korean-C#cindent) 옵션이 활성화일 때는 들여쓰기가 다른 방식으로 변경된다.

<br>

# autoread
#### 타입
`boolean` (default `on`)
#### 범위
`global` or `local to buffer` (global-local)
#### 설명
When a file has been detected to have been changed outside of Vim and it has not been changed inside of Vim, automatically read it again.

When the file has been deleted this is not done, so you have the text from before it was deleted. When it appears again then it is read.

<br>

# autowrite
#### 타입
`boolean` (default `off`)
#### 범위
`global`
#### 설명
Write the contents of the file, if it has been modified, on each `:next`, `:rewind`, `:last`, `:first`, `:previous`, `:stop`, `:suspend`, `:tag`, `:!`, `:make`, `CTRL-]` and `CTRL-^` command; and when a `:buffer`, `CTRL-O`, `CTRL-I`, `A-Z0-9`, or `A-Z0-9` command takes one to another file.

A buffer is not written if it becomes hidden, e.g. when [bufhidden](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-Korean-B#bufhidden) is set to `"hide"` and `:next` is used.
	
Note that for some commands the [autowrite](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-Korean-A#autowrite) option is not used, see [autowriteall](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-Korean-A#autowriteall) for that.

Some buffers will not be written, specifically when [buftype](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-Korean-B#buftype) is `"nowrite"`, `"nofile"`, `"terminal"` or `"prompt"`.

<br>

# autowriteall
#### 타입
`boolean` (default `off`)
#### 범위
`global`
#### 설명
Like [autowrite](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-Korean-A#autowrite), but also used for commands `:edit`, `:enew`, `:quit`, `:qall`, `:exit`, `:xit`, `:recover` and closing the Vim window. Setting this option also implies that Vim behaves like [autowrite](https://github.com/Glory-Day/Configurations/wiki/NeoVim-Options-Korean-A#autowrite) has been set.