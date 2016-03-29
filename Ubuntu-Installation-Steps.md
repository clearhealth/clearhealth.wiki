*Installing Memcache*
For distributions that do not have a native memcache package you will need to install from source:
<pre>
wget http://memcached.googlecode.com/files/memcached-1.4.1.tar.gz
[untar]
./configure
make
make install
</pre>

Then to run memcached (-m 64 is the amount of memory dedicated, small systems are probably ok for 64m, big installs need much more, commercially we run 2-4GB or use separate memcache servers) :
<pre>
/usr/local/bin/memcached -d -m 64 -u nobody -p 11211
</pre>

You also need to have the php-memcache extension installed. Some distributions have a package if not user pear/pecl:

<pre>
pecl install memcache
</pre>

Add a /etc/php.d/memcache.ini file (most redhat based distros, others vary on location):

<pre>
; Enable memcache extension module
extension=memcache.so

; Options for the memcache module

; Whether to transparently failover to other servers on errors
;memcache.allow_failover=1
; Defines how many servers to try when setting and getting data.
;memcache.max_failover_attempts=20
; Data will be transferred in chunks of this size
;memcache.chunk_size=8192
; The default TCP port number to use when connecting to the memcached server 
;memcache.default_port=11211
; Hash function {crc32, fnv}
;memcache.hash_function=crc32
; Hash strategy {standard, consistent}
;memcache.hash_strategy=standard

; Options to use the memcache session handler

; Use memcache as a session handler
;session.save_handler=memcache
; Defines a comma separated of server urls to use for session storage
;session.save_path="tcp://localhost:11211?persistent=1&weight=1&timeout=1&retry_interval=15"
</pre>

*Installing APC*
For distributions that do not have a native php-apc package use pear/pecl:

<pre>
pecl install apc
</pre>

Add a /etc/php.d/apc.ini file (most redhat based distros, others vary on location):
<pre>
extension=apc.so
apc.enabled=1
apc.shm_segments=1
apc.optimization=0
; for apc.shm_size, 32mb is often the limit per segment on linux
apc.shm_size=32
apc.ttl=7200
apc.user_ttl=7200
apc.num_files_hint=1024
apc.mmap_file_mask=/tmp/apc.XXXXXX
;apc.enable_cli=1
;LINE BELOW NEEDED FOR FILE UPLOADS TO WORK AND SHOW PROGRESS
apc.rfc1867 = On
</pre>