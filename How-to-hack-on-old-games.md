here's a quick tutorial how i got room55.asc of *"Leisure Suit Larry 2 - Point and Click"* to compile with `ascc`.

(since it's made with old AGS, in particular version 2.61, the .exe contains source code of all rooms, which can be extracted automatically with agsutils).

context and download are available in commit message/comments on https://github.com/rofl0r/agsutils/commit/070c94bbbd45fc3df741732d27fb592af9aa40e2

first i extracted the game with agsex, which automates the task and creates a makefile to recreate everything from changed assembly/files when running `make`: `agsex Larry\ 2.exe F O`

then i tried to compile O/room55.asc with ascc, and got this error:

```
$ ascc -g O/room55.asc -o room55.o
Error (line 346): undefined symbol 'LARRY'
```

i looked into the .asc file to see code at that spot

```c
function object1_c() {
  // script for object1: Talk to object
MoveCharacterBlocking(LARRY,189,160,0);
FaceLocation(LARRY, 189,0);
```

corresponding assembly in O/room55.s extracted by agsex:

```asm
object1_c$0: ; 0 args 
        sourceline 344
        thisaddr 1847 
        sourceline 346
        li ax, 0  
        farpush ax
        li ax, 160
        farpush ax  
        li ax, 189
        farpush ax 
        li ax, 1
        farpush ax
        setfuncargs 4 
        li ax, MoveCharacterBlocking
```

last argument in asm pushed is first argument in function call parameter list in C.
therefore `MoveCharacterBlocking(LARRY,189,160,0);` is equivalent to `MoveCharacterBlocking(1,189,160,0);`

this allows to use preprocessor to replace LARRY with 1. next error:

```
ascc -DLARRY=1 -g O/room55.asc -o room55.o
Error (line 377): Undefined token 'add_score' 
```

in .asc:
```c
      add_score(5);
```
looking for where the function is defined - usually in globalscript.s if it isn't a built-in func.

```
nano O/globalscript.s
add_score$1: ; 1 args 
```

i decided to put both LARRY 1 and prototype for add_score into a dedicated header larry.h.

contents:
```c
#define LARRY 1
import void add_score(int amount);
```

next call to ascc adds larry.h to include headers list.

```
$ ascc -H O/larry.h -g O/room55.asc -o room55.o
Error (line 427): undefined symbol 'trite'
```

in .asc:
```
function object1_d() {
	GetGlobalString(1,trite);
	Display("\"I'm not your buddy, you ugly Americano. %s\"", trite);
```

trite is not defined in any other asm file.
```
find -name '*.s' | xargs grep trite
no result
```

looking into systemhdrs/agsdefns.sh to find out what GetGlobalString expects.

```c
import void GetGlobalString(int stringID, string buffer);
```

so it is a string, alright.
i tried some variations in header until i got the right syntax that would emit the same bytecode than before in the .s file.

correct is:
```c
string trite;
```
(i.e. without import). probably the string is added in some IDE window and put into a hidden header passed to compile.
we can also see that the string is not imported because the asm in the original .s file references data section (variable name
starts with @ and is in .data):

O/room55.s

```asm
        sourceline 427
        li mar, @var003796
        memread4 ax 
        farpush ax
        li ax, 1
        farpush ax
        setfuncargs 2
        li ax, GetGlobalString
        farcall ax 
...

.data
string var003596 = 0
int var003796 = .data + 3596
string var003800 = 0
```

agsutils commit 33460b275c77566975a0e91ec5ffc7520aa88692 has this commit message which i found useful for testing.

```
    the game 1213 episode 1 was made with 2.6.1 and uses a string type,
    which uses a hardcoded length of 200.
    the buffer is allocated in the data section, immediately followed
    by a "pointer" to it (via FIXUP_DATADATA reference).
```

added trite to header, next try:
 
```
Error (line 438): Undefined token 'start_cutscene' 
```

in .asc:
```c
     start_cutscene();
```
tells us its a simple void func without prarams, added `void start_cutscene();` to larry.h.

next error:

```
Error (line 451): Undefined token 'end_cutscene' 
```

in C `end_cutscene();` - it's void func() again so add it too.

```
$ ascc -H O/larry.h -g O/room55.asc -o room55.o
```

success!
i now disassembled room55.o with `agsdisas room55.o` and diffed old room55.s with new one.
since the compiler emitted some instructions that 2.61 engine doesn't know yet, i implemented 
command line options -A and -a in ascc to specify API and ABI version, respectively.

`ascc -H O/larry.h -o room55.o -A 261 -a 261 -g O/room55.asc`

final contents of larry.h
```c
#define LARRY 1
import void add_score(int amount);
string trite;
import void start_cutscene();
import void end_cutscene();
```