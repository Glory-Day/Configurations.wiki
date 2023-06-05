# A
### allowrevins
#### 타입
`boolean` (기본적으로 `off` 상태)
#### 범위
`global`
#### 설명
삽입 및 명령 모드에서 `CTRL-_` 명령어를 허용한다. `SHIFT-_` 명령어 대신에 `CTRL-_` 명령어를 실수로 입력한 사용자가 역삽입 모드로 전환되어 다른 모드로 전환을 못하는 상황을 방지하기 위해 이 기능은 기본적으로 해제되어있다. 자세한 설명은 `revins` 명령어를 참조.

<br>

### ambiwidth
#### 타입
`string` (기본적으로 `single` 상태)
#### 범위
`global`
#### 설명
인코딩이나 글꼴에 따라 전각/반각 여부가 달라지는 문자(유로, 등록 기호, 저작권 기호, 그리스 문자, 키릴 문자)의 너비를 설정한다.
	
현재 사용 가능한 값으로 두 가지가 아래와 같이 있다.
+ `single`<br>
US-ASCII의 문자와 동일한 너비를 사용한다. (반각으로 표현)
+ `double`<br>
ASCII 문자 너비의 두 배를 사용한다. (전각으로 표현)
	
`listchars` 또는 `fillchars`에 전각 문자가 포함된 경우 `double` 값을 사용할 수 없다. 이러한 문제는 `setcellwidths()`를 호출할 때도 발생할 수 있다.

`setcellwidth()`로 지정된 문자에 대해 값이 재정의됩니다.
	
글리프(글꼴 파일에서의 문자)의 너비는 기존의 CJK 인코딩에서 사용하는 옥텟(8비트)의 수에 따라 결정된다. CJK 인코딩에서 유로, 등록 기호, 그리스/키릴 문자는 두 개의 옥텟으로 표시되므로 해당 글꼴은 전각 문자로 표시된다. 이것은 텍스트 파일에서 표를 만드는 데 사용되는 일부 괘선 문자에도 해당된다. 따라서 GUI Vim에 CJK 글꼴을 사용하거나 Vim이 CJK 글꼴을 사용하는 터미널(에뮬레이터) 내에서 실행되는 경우(또는 Vim이 `-cjkwidth` 옵션으로 호출되는 xterm 내부에서 실행되는 경우) 해당 옵션은 Vim이 인식하는 너비와 CJK 글꼴의 글리프 너비를 일치하도록 `double`로 설정해야 한다. 만약에 시스템 로케일이 CJK 로케일 중 하나로 설정된 경우에는 CJK MS-Windows에서 `double`로 설정해야 할 수도 있다.

<br>

### autochdir
#### Type
`boolean` (default `off`)
#### Scope
`global`
#### Description
When on, Vim will change the current working directory whenever you open a file, switch buffers, delete a buffer or open/close a window. It will change to the directory containing the file which was opened or selected. When a buffer has no name it also has no directory, thus the current directory won't change when navigating to it.

<br>

### arabic
#### Type
`boolean` (default `off`)
#### Scope
`local to window`
#### Description
This option can be set to start editing Arabic text.
	
Setting this option will :
+ Set the `rightleft` option, unless `termbidi` is set.
+ Set the `arabicshape` option, unless `termbidi` is set.
+ Set the `keymap` option to `arabic`; in Insert mode `CTRL-^` toggles between typing English and Arabic key mapping.
+ Set the `delcombine` option
	
Resetting this option will :
+ Reset the `rightleft` option.
+ Disable the use of `keymap` (without changing its value). Note that `arabicshape` and `delcombine` are not reset (it is a global option).

<br>

### arabicshape
#### Type
`boolean` (default `on`)
#### Scope
`global`
#### Description
When on and `termbidi` is off, the required visual character corrections that need to take place for displaying the Arabic language take effect. Shaping, in essence, gets enabled.

The term is a broad one which encompasses:
1. The changing/morphing of characters based on their location within a word (initial, medial, final and stand-alone).
2. The enabling of the ability to compose characters
3. The enabling of the required combining of some characters

When disabled the display shows each character's true stand-alone form.

<br>

### autochdir
#### Type
`boolean` (default `off`)
#### Scope
`global`
#### Description
When on, Vim will change the current working directory whenever you open a file, switch buffers, delete a buffer or open/close a window.

It will change to the directory containing the file which was opened or selected. When a buffer has no name it also has no directory, thus the current directory won't change when navigating to it.

<br>

### autoindent
#### Type
`boolean` (default `on`)
#### Scope
`local to buffer`
#### Description
Copy indent from current line when starting a new line (typing `CR` in Insert mode or when using the `o` or `O` command). If you do not type anything on the new line except `BS` or `CTRL-D` and then type `Esc`, `CTRL-O` or `CR`, the indent is deleted again. Moving the cursor to another line has the same effect, unless the `I` flag is included in `cpoptions`.

When autoindent is on, formatting (with the `gq` command or when you reach `textwidth` in Insert mode) uses the indentation of the first line.
	
When `smartindent` or `cindent` is on the indent is changed in a different way.

<br>

### autoread
#### Type
`boolean` (default `on`)
#### Scope
`global` or `local to buffer` (global-local)
#### Description
When a file has been detected to have been changed outside of Vim and it has not been changed inside of Vim, automatically read it again.

When the file has been deleted this is not done, so you have the text from before it was deleted. When it appears again then it is read.

<br>

### autowrite
#### Type
`boolean` (default `off`)
#### Scope
`global`
#### Description
Write the contents of the file, if it has been modified, on each `:next`, `:rewind`, `:last`, `:first`, `:previous`, `:stop`, `:suspend`, `:tag`, `:!`, `:make`, `CTRL-]` and `CTRL-^` command; and when a `:buffer`, `CTRL-O`, `CTRL-I`, `A-Z0-9`, or `A-Z0-9` command takes one to another file.

A buffer is not written if it becomes hidden, e.g. when `bufhidden` is set to `hide` and `:next` is used.
	
Note that for some commands the `autowrite` option is not used, see `autowriteall` for that.

Some buffers will not be written, specifically when `buftype` is `nowrite`, `nofile`, `terminal` or `prompt`.

<br>

### autowriteall
#### Type
`boolean` (default `off`)
#### Scope
`global`
#### Description
Like `autowrite`, but also used for commands `:edit`, `:enew`, `:quit`, `:qall`, `:exit`, `:xit`, `:recover` and closing the Vim window. Setting this option also implies that Vim behaves like `autowrite` has been set.

<br>

# B
### 
#### Type

#### Scope

#### Description


<br>