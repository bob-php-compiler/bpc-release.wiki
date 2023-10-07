![php->scheme->c->elf/.so](https://bpc.dev/bpc.svg)

Technically, BPC is a transpiler with its own PHP runtime and extension implementation.

## 1. bpc transpile php to bigloo scheme

Every time you run `bpc` to compile a php program, a hidden folder named `.bpc-build-PID` created to store the intermediate files.

```shell
$ rm -rf .bpc-build-*
$ bpc a.php
$ tree .bpc-build-XXXX/
.bpc-build-XXXX/
├── 8d2a07c8f631ccabba61a414d7fd2cfc.scm
├── 8d2a07c8f631ccabba61a414d7fd2cfc_u.o
├── a-classes.scm
├── a-classes_u.o
├── a.scm
├── a_u.o
├── build.ninja
├── main.c
└── main_u.o

0 directories, 9 files
```

`a.scm` is the program entry.

`8d2a07c8f631ccabba61a414d7fd2cfc.scm`  is the transpiled bigloo scheme code of a.php.

`a-classes.scm` has nothing useful code as a.php contains none class definition.

## 2. bigloo transpile scheme to c

`bigloo` remove the intermediate c file by default, to keep c source files, pass option `-rm` to bigloo.

```shell
$ rm -rf .bpc-build-*
$ bpc --bopt -rm a.php
$ tree .bpc-build-XXXX/
.bpc-build-XXXX/
├── 8d2a07c8f631ccabba61a414d7fd2cfc.scm
├── 8d2a07c8f631ccabba61a414d7fd2cfc_u.c
├── 8d2a07c8f631ccabba61a414d7fd2cfc_u.o
├── a-classes.scm
├── a-classes_u.c
├── a-classes_u.o
├── a.scm
├── a_u.c
├── a_u.o
├── build.ninja
├── main.c
└── main_u.o

0 directories, 12 files
```

Now you see the `.c` files.

You are encouraged to open the `.scm` and `.c` files to view its contents, and you will be sure that I did not lie on **BPC achieves 100% PHP source code protection**.

## 3. under the hood

By pass `-v ` option to `bpc`, you can see the whole transpile/compile process.

```shell
$ bpc -v a.php
bpc/x.x.x
licensed to xxx@xx.xx, expired at YYYY-MM-DD
Compiling standalone target:
  output-path: /tmp/bpc/a
  source-files: (/tmp/bpc/a.php)

options: (...)

input-file->ast
  [1/1] /tmp/bpc/a.php
prepare transform
  [1/1] /tmp/bpc/a.php
do transform
  [1/1] /tmp/bpc/a.php
set parent
  [1/1] /tmp/bpc/a.php
declare
  [1/1] /tmp/bpc/a.php
container analysis
  [1/1] /tmp/bpc/a.php
output classes
generate code
  [1/1] /tmp/bpc/a.php
output prologue
generate build.ninja
run ninja
[4/4] link ../a (dynamically linked)
```

and you can pass `-v2` or `-v3` or `-v4` to see more details if you like.
