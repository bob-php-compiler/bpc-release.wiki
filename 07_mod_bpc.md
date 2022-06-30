## 1. Install libapache2-mod-bpc.tar.gz

`mod_bpc` is an apache2 module,  much like `mod_php`.

So you need install `apache2` and enable `mpm_prefork` first.

```shell
$ sudo apt install apache2
$ sudo a2dismod mpm_event
$ sudo a2enmod mpm_prefork
$ sudo systemctl restart apache2
```

Now install mod_bpc.

```shell
$ sudo tar -C / -zxf libapache2-mod-bpc.tar.gz
$ sudo ldconfig
$ sudo a2enmod bpc
```

and hold on here, if you try to `restart` apache, you will fail.

## 2. A tiny simple web project for test

```shell
$ mkdir /tmp/bpchello
$ cd /tmp/bpchello/
$ cat -n hello.php 
     1	<html>
     2	<head>
     3	<link rel="stylesheet" href="hello.css">
     4	</head>
     5	<body>
     6	<h1><?php echo "Hello from mod_bpc!"; ?></h1>
     7	<script src="hello.js"></script>
     8	</body>
     9	</html>
$ cat -n hello.css 
     1	body {
     2	    padding: 30px;
     3	}
     4	
     5	h1 {
     6	    border: 1px solid #ddd;
     7	    padding: 15px;
     8	}
$ cat -n hello.js 
     1	document.getElementsByTagName('h1')[0].innerHTML += '<br>Hello from hello.js';
$ cat -n phpinfo.php 
     1	<?php
     2	
     3	phpinfo();
$ bpc -l bpchello hello.php phpinfo.php hello.css hello.js
$ sudo bpc -l bpchello --install
bpc/x.x.x
licensed to xxx@xx.xxx, expired at YYYY-MM-DD
installing to /usr/local/lib ....
strip libbpchello_u-4.4a.so first
copy libbpchello_u-4.4a.so to /usr/local/lib/libbpchello_u-4.4a.so ok
copy libbpchello_u-4.4a.a to /usr/local/lib/libbpchello_u-4.4a.a ok
copy bpchello.heap to /usr/local/lib/bpchello.heap ok
copy bpchello.sch to /usr/local/lib/bpchello.sch ok
done.
```

By default, bpc compile files with ext `.php,.inc,.phtml` as php source file, and others as resouce file, such as `.css,.js,.png,.jpg ...`.

You  can change this by `--php-exts` option.

## 3. Config Apache VirtualHost

```shell
$ cat -n /etc/apache2/sites-available/bpchello.me.conf 
     1	#BpcConfigFile "/etc/bpc.conf"
     2	
     3	<VirtualHost *:80>
     4	    ServerName bpchello.me
     5	    DocumentRoot /var/www/bpchello.me
     6	
     7	    <Directory /var/www/bpchello.me>
     8	        Options -Indexes
     9	        DirectoryIndex index.php
    10	
    11	        RewriteEngine On
    12	        RewriteCond %{REQUEST_FILENAME} -s [OR]
    13	        RewriteCond %{REQUEST_FILENAME} -l [OR]
    14	        RewriteCond %{REQUEST_FILENAME} -d
    15	        RewriteRule ^.*$ - [L]
    16	        RewriteRule ^.*$ $0 [H=application/x-httpd-bpc,L]
    17	
    18	        BpcProjectName "bpchello"
    19	    </Directory>
    20	
    21	    ErrorLog /var/log/apache2/bpc-error.log
    22	    CustomLog /var/log/apache2/bpc.log combined
    23	</VirtualHost>
```

You can create a new `bpc.conf` and `bpc.ini` for apache if you like.

`mod_bpc` add two directive to apache, `BpcConfigFile` and `BpcProjectName`, the former is a global config, and the later is per virtualhost, and `mod_bpc` expects `mod_rewrite` enabled.

```shell
$ sudo a2enmod rewrite
```

`mod_bpc` loads web project `.so` files as `weblibs` set in `bpc.conf`

```shell
$ cat /usr/local/etc/bpc.conf
    # omit unchanged lines
    21	
    22	; php applications apache2 mod_bpc.so will load
    23	(web-libs bpchello)
```

Apache need `DocumentRoot /var/www/bpchello.me` exists.

```shell
$ sudo mkdir /var/www/bpchello.me
$ sudo a2ensite bpchello.me.conf
```

Now you can `restart` apache.

```shell
$ sudo systemctl restart apache2
```

## 4. Visit bpchello.me

Edit your `/etc/hosts` to resolve bpchello.me to your apache2 server IP.

In my case:

```shell
192.168.3.240 bpchello.me
```

1. visit http://bpchello.me

    ![index](index.png)

    It's correct, as `/var/www/bpchello.me` is an empty folder and `Options -Indexes`,  so apache response `403 Forbidden`.

2. visit http://bpchello.me/index.php

    ![index.php](index.php.png)

    It's also correct, as `libbpchello_u-4.4a.so` has no `index.php`, so mod_bpc response `404 Not Found`.

3. visit http://bpchello.me/hello.php

    ![hello.php](hello.php.png)

    you can see `hello.css` and `hello.js` both worked.

4. visit http://bpchello.me/phpinfo.php

    ![phpinfo.php](phpinfo.php.png)