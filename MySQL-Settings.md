The mysqltuner.pl generates mysql preformance tweeks

	 root@www:~# ./mysqltuner.pl 
	 >>  MySQLTuner 1.4.0 - Major Hayden <major@mhtx.net>
	 >>  Bug reports, feature requests, and downloads at http://mysqltuner.com/
	 >>  Run with '--help' for additional options and output filtering
	[OK] Logged in using credentials from debian maintenance account.
	[OK] Currently running supported MySQL version 5.5.34-0ubuntu0.13.04.1
	[OK] Operating on 64-bit architecture

	-------- Storage Engine Statistics -------------------------------------------
	[--] Status: +ARCHIVE +BLACKHOLE +CSV -FEDERATED +InnoDB +MRG_MYISAM 
	[--] Data in MyISAM tables: 21M (Tables: 49)
	[--] Data in InnoDB tables: 35M (Tables: 18)
	[--] Data in PERFORMANCE_SCHEMA tables: 0B (Tables: 17)
	[!!] Total fragmented tables: 24

	-------- Security Recommendations  -------------------------------------------
	[!!] User '@localhost' has no password set.
	[!!] User '@www' has no password set.

	-------- Performance Metrics -------------------------------------------------
	[--] Up for: 24m 51s (3K q [2.502 qps], 265 conn, TX: 10M, RX: 465K)
	[--] Reads / Writes: 98% / 2%
	[--] Total buffers: 192.0M global + 2.7M per thread (151 max threads)
	[OK] Maximum possible memory usage: 597.8M (60% of installed RAM)
	[OK] Slow queries: 0% (0/3K)
	[OK] Highest usage of available connections: 1% (2/151)
	[OK] Key buffer size / total MyISAM indexes: 16.0M/12.8M
	[!!] Key buffer hit rate: 66.1% (40K cached / 13K reads)
	[OK] Query cache efficiency: 40.2% (1K cached / 2K selects)
	[OK] Query cache prunes per day: 0
	[OK] Sorts requiring temporary tables: 0% (0 temp sorts / 565 sorts)
	[OK] Temporary tables created on disk: 25% (112 on disk / 448 total)
	[OK] Thread cache hit rate: 99% (2 created / 265 connections)
	[OK] Table cache hit rate: 24% (109 open / 449 opened)
	[OK] Open file limit used: 14% (147/1K)
	[OK] Table locks acquired immediately: 100% (1K immediate / 1K locks)
	[OK] InnoDB buffer pool / data size: 128.0M/35.1M
	[OK] InnoDB log waits: 0
	-------- Recommendations -----------------------------------------------------
	General recommendations:
	    Run OPTIMIZE TABLE to defragment tables for better performance
	    MySQL started within last 24 hours - recommendations may be inaccurate
	    Enable the slow query log to troubleshoot bad queries 

To list the mysqld settings

     mysqld --help --verbose

To find the mysql config file

	root@www:~# sudo find / -name "*.cnf"
	/root/.my.cnf
	/etc/ssl/openssl.cnf
	/etc/mysql/debian.cnf
	/etc/mysql/my.cnf
	/etc/mysql/conf.d/mysqld_safe_syslog.cnf
	/usr/lib/ssl/openssl.cnf
	/usr/share/doc/mysql-server-5.5/examples/my-small.cnf
	/usr/share/ssl-cert/ssleay.cnf

The original config file

	[client]
	port		= 3306
	socket		= /var/run/mysqld/mysqld.sock

	# This was formally known as [safe_mysqld]. Both versions are currently parsed.
	[mysqld_safe]
	socket		= /var/run/mysqld/mysqld.sock
	nice		= 0

	[mysqld]
	user		= mysql
	pid-file	= /var/run/mysqld/mysqld.pid
	socket		= /var/run/mysqld/mysqld.sock
	port		= 3306
	basedir		= /usr
	datadir		= /var/lib/mysql
	tmpdir		= /tmp
	lc-messages-dir	= /usr/share/mysql
	skip-external-locking
	#
	# Instead of skip-networking the default is now to listen only on
	# localhost which is more compatible and is not less secure.
	bind-address		= 127.0.0.1
	#
	# * Fine Tuning
	#
	key_buffer		= 16M
	max_allowed_packet	= 16M
	thread_stack		= 192K
	thread_cache_size       = 8
	# This replaces the startup script and checks MyISAM tables if needed
	# the first time they are touched
	myisam-recover         = BACKUP
	#max_connections        = 100
	#table_cache            = 64
	#thread_concurrency     = 10
	#
	# * Query Cache Configuration
	#
	query_cache_limit	= 1M
	query_cache_size        = 16M
	#
	# * Logging and Replication
	#
	# Both location gets rotated by the cronjob.
	# Be aware that this log type is a performance killer.
	# As of 5.1 you can enable the log at runtime!
	#general_log_file        = /var/log/mysql/mysql.log
	#general_log             = 1
	#
	# Error log - should be very few entries.
	#
	log_error = /var/log/mysql/error.log
	#
	# Here you can see queries with especially long duration
	#log_slow_queries	= /var/log/mysql/mysql-slow.log
	#long_query_time = 2
	#log-queries-not-using-indexes
	#
	# The following can be used as easy to replay backup logs or for replication.
	# note: if you are setting up a replication slave, see README.Debian about
	#       other settings you may need to change.
	#server-id		= 1
	#log_bin			= /var/log/mysql/mysql-bin.log
	expire_logs_days	= 10
	max_binlog_size         = 100M
	#binlog_do_db		= include_database_name
	#binlog_ignore_db	= include_database_name
	#
	# * InnoDB
	#
	# InnoDB is enabled by default with a 10MB datafile in /var/lib/mysql/.
	# Read the manual for more InnoDB related options. There are many!
	#
	# * Security Features
	#
	# Read the manual, too, if you want chroot!
	# chroot = /var/lib/mysql/
	#
	# For generating SSL certificates I recommend the OpenSSL GUI "tinyca".
	#
	# ssl-ca=/etc/mysql/cacert.pem
	# ssl-cert=/etc/mysql/server-cert.pem
	# ssl-key=/etc/mysql/server-key.pem

	[mysqldump]
	quick
	quote-names
	max_allowed_packet	= 16M

	[mysql]
	#no-auto-rehash	# faster start of mysql but no tab completition

	[isamchk]
	key_buffer		= 16M

	#
	# * IMPORTANT: Additional settings that can override those from this file!
	#   The files must end with '.cnf', otherwise they'll be ignored.
	#
	!includedir /etc/mysql/conf.d/