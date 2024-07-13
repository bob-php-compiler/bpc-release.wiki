## 1. static link

By default, BPC creates dynamically linked executable.

```shell
$ ldd sayhi
	linux-vdso.so.1 (0x00007ffd225aa000)
	libphp-openssl_u-4.4a.so => /usr/local/lib/libphp-openssl_u-4.4a.so (0x00007f91386d6000)
	libphp-pdo_sqlite_u-4.4a.so => /usr/local/lib/libphp-pdo_sqlite_u-4.4a.so (0x00007f91384cd000)
	libphp-pdo_mysql_u-4.4a.so => /usr/local/lib/libphp-pdo_mysql_u-4.4a.so (0x00007f91382c0000)
	libphp-pdo_u-4.4a.so => /usr/local/lib/libphp-pdo_u-4.4a.so (0x00007f9138091000)
	libphp-filter_u-4.4a.so => /usr/local/lib/libphp-filter_u-4.4a.so (0x00007f9137e7f000)
	libphp-session_u-4.4a.so => /usr/local/lib/libphp-session_u-4.4a.so (0x00007f9137c5a000)
	libphp-zlib_u-4.4a.so => /usr/local/lib/libphp-zlib_u-4.4a.so (0x00007f9137a52000)
	libphp-sysvsem_u-4.4a.so => /usr/local/lib/libphp-sysvsem_u-4.4a.so (0x00007f913784b000)
	libphp-curl_u-4.4a.so => /usr/local/lib/libphp-curl_u-4.4a.so (0x00007f9137626000)
	libphp-fileinfo_u-4.4a.so => /usr/local/lib/libphp-fileinfo_u-4.4a.so (0x00007f9136ab3000)
	libphp-json_u-4.4a.so => /usr/local/lib/libphp-json_u-4.4a.so (0x00007f91368a6000)
	libphp-mbstring_u-4.4a.so => /usr/local/lib/libphp-mbstring_u-4.4a.so (0x00007f9136596000)
	libphp-pcre_u-4.4a.so => /usr/local/lib/libphp-pcre_u-4.4a.so (0x00007f91362e7000)
	libphp-date_u-4.4a.so => /usr/local/lib/libphp-date_u-4.4a.so (0x00007f9135fb9000)
	libphp-posix_u-4.4a.so => /usr/local/lib/libphp-posix_u-4.4a.so (0x00007f9135da7000)
	libphp-std_u-4.4a.so => /usr/local/lib/libphp-std_u-4.4a.so (0x00007f91359e4000)
	libphp-runtime_u-4.4a.so => /usr/local/lib/libphp-runtime_u-4.4a.so (0x00007f9135706000)
	libbigloogc-4.4a.so => /usr/local/lib/bigloo/4.4a/libbigloogc-4.4a.so (0x00007f91354a0000)
	libbigloo_u-4.4a.so => /usr/local/lib/bigloo/4.4a/libbigloo_u-4.4a.so (0x00007f9134f20000)
	...
```

Compile with `--static` option will create static linked executable.

First we need install `xxx-dev` packages for static link.

```shell
# Ubuntu 18.04
sudo apt install libpcre3-dev libunistring-dev libglib2.0-dev libargon2-0-dev libmagic-dev libcurl4-openssl-dev libmysqlclient-dev libsqlite3-dev libxml2-dev libgd-dev libexif-dev libwebp-dev libzip-dev libevent-dev

# Ubuntu 20.04/22.04
sudo apt install libpcre3-dev libunistring-dev libglib2.0-dev libargon2-dev libmagic-dev libbz2-dev libcurl4-openssl-dev libmysqlclient-dev libsqlite3-dev libxml2-dev libgd-dev libexif-dev libwebp-dev libzip-dev libevent-dev

# Ubuntu 24.04
sudo apt install libpcre3-dev libunistring-dev libglib2.0-dev libargon2-dev libmagic-dev libcurl4-openssl-dev libmysqlclient-dev libsqlite3-dev libxml2-dev libgd-dev libexif-dev libwebp-dev libzip-dev libevent-dev
```

Then, compile.

```shell
$ bpc -v --static -o sayhi main.php inc1.php inc2.php
bpc/x.x.x
licensed to xxx@xx.xxx, expired at YYYY-MM-DD
Compiling standalone target:
  output-path: sayhi
  source-files: (/tmp/bpc/main.php /tmp/bpc/inc1.php /tmp/bpc/inc2.php)

options: (...)

input-file->ast
  [1/3] /tmp/bpc/main.php
  [2/3] /tmp/bpc/inc1.php
  [3/3] /tmp/bpc/inc2.php
prepare transform
  [1/3] /tmp/bpc/inc2.php
  [2/3] /tmp/bpc/inc1.php
  [3/3] /tmp/bpc/main.php
do transform
  [1/3] /tmp/bpc/inc2.php
  [2/3] /tmp/bpc/inc1.php
  [3/3] /tmp/bpc/main.php
set parent
  [1/3] /tmp/bpc/inc2.php
  [2/3] /tmp/bpc/inc1.php
  [3/3] /tmp/bpc/main.php
declare
  [1/3] /tmp/bpc/inc2.php
  [2/3] /tmp/bpc/inc1.php
  [3/3] /tmp/bpc/main.php
container analysis
  [1/3] /tmp/bpc/inc2.php
  [2/3] /tmp/bpc/inc1.php
  [3/3] /tmp/bpc/main.php
output classes
generate code
  [1/3] /tmp/bpc/inc2.php
  [2/3] /tmp/bpc/inc1.php
  [3/3] /tmp/bpc/main.php
output prologue
generate build.ninja
run ninja
[6/6] link ../sayhi (statically linked)
$ ldd sayhi 
	linux-vdso.so.1 (0x00007ffcd3a8a000)
	libdl.so.2 => /lib/x86_64-linux-gnu/libdl.so.2 (0x00007fa41f007000)
	libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007fa41ec16000)
	/lib64/ld-linux-x86-64.so.2 (0x00007fa4206fa000)
	...
```

Now the `libphp-*.so` and `libbigloo*.so` are all static linked, and there are still many others `.so` files not static linked, that's because these `.so` files come with **Ubuntu-18.04/20.04/22.04/24.04-amd64** by default, so we don't want to static link with them.

## 2. compile many php files

What if you have hundreds or thousands of php files to compile in a single project?

You can put the source file list into a file, and compile with `--input-file` option.

Just ensure the entry file at the first line.

```shell
$ cat source.list
main.php
inc1.php
inc2.php
$ bpc -v --input-file source.list
bpc/x.x.x
licensed to xxx@xx.xxx, expired at YYYY-MM-DD
Compiling standalone target:
  output-path: /tmp/bpc/main
  source-files: (/tmp/bpc/main.php /tmp/bpc/inc1.php /tmp/bpc/inc2.php)

options: (...)

input-file->ast
  [1/3] /tmp/bpc/main.php
  [2/3] /tmp/bpc/inc1.php
  [3/3] /tmp/bpc/inc2.php
prepare transform
  [1/3] /tmp/bpc/inc2.php
  [2/3] /tmp/bpc/inc1.php
  [3/3] /tmp/bpc/main.php
do transform
  [1/3] /tmp/bpc/inc2.php
  [2/3] /tmp/bpc/inc1.php
  [3/3] /tmp/bpc/main.php
set parent
  [1/3] /tmp/bpc/inc2.php
  [2/3] /tmp/bpc/inc1.php
  [3/3] /tmp/bpc/main.php
declare
  [1/3] /tmp/bpc/inc2.php
  [2/3] /tmp/bpc/inc1.php
  [3/3] /tmp/bpc/main.php
container analysis
  [1/3] /tmp/bpc/inc2.php
  [2/3] /tmp/bpc/inc1.php
  [3/3] /tmp/bpc/main.php
output classes
generate code
  [1/3] /tmp/bpc/inc2.php
  [2/3] /tmp/bpc/inc1.php
  [3/3] /tmp/bpc/main.php
output prologue
generate build.ninja
run ninja
[6/6] link ../main (dynamically linked)
```

## 3. compile php files to .so

You can compile php files to dynamic shared library, and then use them by link with the `.so` file.

Of course, you should named your library.

```shell
$ rm sayhi
$ mkdir sayhi
$ mv inc1.php inc2.php sayhi/
$ cd sayhi/
$ bpc -v -l sayhi inc1.php inc2.php
bpc/x.x.x
licensed to xxx@xx.xxx, expired at YYYY-MM-DD
building lib: libsayhi_u-4.4a.so, libsayhi_u-4.4a.a, 2 source files
input-file->ast
  [1/2] /tmp/bpc/sayhi/inc1.php
  [2/2] /tmp/bpc/sayhi/inc2.php
prepare transform
  [1/2] /tmp/bpc/sayhi/inc2.php
  [2/2] /tmp/bpc/sayhi/inc1.php
do transform
  [1/2] /tmp/bpc/sayhi/inc2.php
  [2/2] /tmp/bpc/sayhi/inc1.php
set parent
  [1/2] /tmp/bpc/sayhi/inc2.php
  [2/2] /tmp/bpc/sayhi/inc1.php
declare
  [1/2] /tmp/bpc/sayhi/inc2.php
  [2/2] /tmp/bpc/sayhi/inc1.php
container analysis
  [1/2] /tmp/bpc/sayhi/inc2.php
  [2/2] /tmp/bpc/sayhi/inc1.php
output classes
generate code
  [1/2] /tmp/bpc/sayhi/inc2.php
  [2/2] /tmp/bpc/sayhi/inc1.php
output prologue
generate build.ninja
run ninja
[8/8] linking shared library: ../libsayhi_u-4.4a.so
```

The final output are four files:

1. libsayhi_u-4.4a.so
2. libsayhi_u-4.4a.a
3. sayhi.heap
4. sayhi.sch

You can use them in three ways:

1. static linked

    ```shell
    $ cd ..
    $ pwd
    /tmp/bpc
    $ cat -n main.php 
         1	<?php
         2	
         3	if ($argc == 1) {
         4	    include "sayhi/inc1.php";
         5	} else {
         6	    include "sayhi/inc2.php";
         7	}
         8	
         9	sayhi();
        10	
        11	$f = "sayhi";
        12	$f();
    $ bpc -L /tmp/bpc/sayhi/ -u sayhi --static main.php
    $ ./main 
    This is inc1.php
    I am inc1.php
    I am inc1.php
    $ ./main arg1
    This is inc2.php
    I am inc2.php
    I am inc2.php
    ```

2. dynamic linked without `--install`

    ```shell
    $ bpc -L /tmp/bpc/sayhi/ -u sayhi main.php
    $ ./main 
    ./main: error while loading shared libraries: libsayhi_u-4.4a.so: cannot open shared object file: No such file or directory
    $ LD_LIBRARY_PATH=/tmp/bpc/sayhi ./main 
    This is inc1.php
    I am inc1.php
    I am inc1.php
    $ LD_LIBRARY_PATH=/tmp/bpc/sayhi ./main arg1
    This is inc2.php
    I am inc2.php
    I am inc2.php
    ```

3. dynamic linked with `--install`

    ```shell
    $ cd sayhi
    $ sudo bpc -l sayhi --install
    bpc/x.x.x
    licensed to xxx@xx.xxx, expired at YYYY-MM-DD
    installing to /usr/local/lib ....
    strip libsayhi_u-4.4a.so first
    copy libsayhi_u-4.4a.so to /usr/local/lib/libsayhi_u-4.4a.so ok
    copy libsayhi_u-4.4a.a to /usr/local/lib/libsayhi_u-4.4a.a ok
    copy sayhi.heap to /usr/local/lib/sayhi.heap ok
    copy sayhi.sch to /usr/local/lib/sayhi.sch ok
    done.
    $ sudo ldconfig
    $ cd ..
    $ bpc -u sayhi main.php
    $ ./main 
    This is inc1.php
    I am inc1.php
    I am inc1.php
    $ ./main arg1
    This is inc2.php
    I am inc2.php
    I am inc2.php
    ```

## 4. custom bpc.conf

As you can see, even the hello world example has linked all of php extensions.

Can I just link extension what I need?

Yes!

```shell
$ cat -n a.php 
     1	<?php
     2	     echo "hello world\n";
$ cp /usr/local/etc/bpc.conf .
# modify bpc.conf, for hello world we just need php-std
$ cat -n bpc.conf
     1	; used for generate scm file name when compile php scripts
     2	(md5salt "5yy8/wCFWJJVKxtyySdSOM9+tRwIqmRgBu2oc++DTIDmyhT+EqnH0bFUojK1xhJpVUHbINwB9Dx/"
     3	         "qF/79f4vV86Q3seaaNb/ANqzqGX5lnIII7GSJf5A/nXwR/wXY/Ywk+M37Lx8R6XotxqWveCbhNSA")
     4	
     5	; *dynamic-load-path* and bigloo -L -I path
     6	(library "." "/usr/local/lib")
     7	
     8	; extensions
     9	(extensions php-std)
    10	
    11	; flags passed to ld while static linking a binary that uses the named extension
    12	(ldflags runtime    -ldl -lc -lm -l:libgmp.a -l:libpcre.a -lunistring -lresolv -ldl -Wl,--export-dynamic -Wl,--no-as-needed -lgmodule-2.0 -pthread -lgio-2.0 -lgobject-2.0 -lglib-2.0)
    13	(ldflags standard   -lcrypt -largon2)
$ bpc -c bpc.conf a.php
$ ldd a
	linux-vdso.so.1 (0x00007ffcf0322000)
	libphp-std_u-4.4a.so => /usr/local/lib/libphp-std_u-4.4a.so (0x00007fdf41964000)
	libphp-runtime_u-4.4a.so => /usr/local/lib/libphp-runtime_u-4.4a.so (0x00007fdf41686000)
	libbigloogc-4.4a.so => /usr/local/lib/bigloo/4.4a/libbigloogc-4.4a.so (0x00007fdf41420000)
	libbigloo_u-4.4a.so => /usr/local/lib/bigloo/4.4a/libbigloo_u-4.4a.so (0x00007fdf40ea0000)
	libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007fdf40aaf000)
	...
```

Bravo, now only `php-std` linked.

## 5. secret filepath

You may wonder what the purpose of  `md5salt` in bpc.conf.

Recall that in [03_How_BPC_works](03_How_BPC_works.md), we said

> `8d2a07c8f631ccabba61a414d7fd2cfc.scm`  is the transpiled bigloo scheme code of a.php.

```php
<?php

$s = "5yy8/wCFWJJVKxtyySdSOM9+tRwIqmRgBu2oc++DTIDmyhT+EqnH0bFUojK1xhJpVUHbINwB9Dx/"
    . "/tmp/bpc/a.php"
    . "qF/79f4vV86Q3seaaNb/ANqzqGX5lnIII7GSJf5A/nXwR/wXY/Ywk+M37Lx8R6XotxqWveCbhNSA";
echo md5($s); // 8d2a07c8f631ccabba61a414d7fd2cfc
```

## 6. reverse secret

As php file name has been encrypted, what if when we encounter warning or error?

```shell
$ cat -n err.php 
     1	<?php
     2	
     3	var_dump(mb_substr("abc", new stdclass));
     4	
     5	f();
$ bpc -d display_errors=on err.php
$ ./err 

Warning: mb_substr() expects parameter 2 to be integer, object given in %fa3bcfae643511f2f137d6e8492807ce/%f051aa051c8b703bf4959bd61a47d5de on line 3
NULL

Fatal error: Uncaught Error: Call to undefined function %74a30256954384ef3b7e20d6240ef3b9() in %fa3bcfae643511f2f137d6e8492807ce/%f051aa051c8b703bf4959bd61a47d5de:5
Stack trace:
#0 {main}
  thrown in %fa3bcfae643511f2f137d6e8492807ce/%f051aa051c8b703bf4959bd61a47d5de on line 5
```

When `bpc` running, it records all the md5 value and raw input into the file `md5.map`,

and there's a simple program called `bpc-md5-reverse` can replace the md5 value to its original input according to `md5.map`.

```shell
$ bpc-md5-reverse 
usage: bpc-md5-reverse /path/to/md5.map < /path/to/md5.out
$ ./err | bpc-md5-reverse md5.map 

Warning: mb_substr() expects parameter 2 to be integer, object given in bpc/err.php on line 3
NULL

Fatal error: Uncaught Error: Call to undefined function f() in bpc/err.php:5
Stack trace:
#0 {main}
  thrown in bpc/err.php on line 5
```

This is actually what `BPC_AUTO_RUN=TRUE` does under the hoold.

```shell
$ BPC_AUTO_RUN=TRUE bpc -d display_errors=on err.php

Warning: mb_substr() expects parameter 2 to be integer, object given in bpc/err.php on line 3
NULL

Fatal error: Uncaught Error: Call to undefined function f() in bpc/err.php:5
Stack trace:
#0 {main}
  thrown in bpc/err.php on line 5
```
