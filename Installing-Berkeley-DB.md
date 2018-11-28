NB: Berkeley DB is no longer required, because it was too complicated to compile on windows.

## The errors you see

If you see the following, you need to install BerkeleyDB STL headers, or tell R where to find them.

Windows/g++
```
* installing *source* package 'PeakSegDisk' ...
** libs

*** arch - i386
C:/Rtools/mingw_32/bin/g++  -std=gnu++11 -I"c:/R/include" -DNDEBUG          -O2 -Wall  -mtune=generic -c PeakSegFPOPLog.cpp -o PeakSegFPOPLog.o
PeakSegFPOPLog.cpp:6:26: fatal error: dbstl_vector.h: No such file or directory
 #include <dbstl_vector.h>
                          ^
compilation terminated.
make: *** [c:/R/etc/i386/Makeconf:216: PeakSegFPOPLog.o] Error 1
ERROR: compilation failed for package 'PeakSegDisk'
```

Ubuntu/g++
```
* installing *source* package ‘PeakSegDisk’ ...
** libs
g++ -std=c++0x -I/home/thocking/lib64/R/include -DNDEBUG  -I/usr/local/include    -fpic  -g -O2 -c PeakSegFPOPLog.cpp -o PeakSegFPOPLog.o
PeakSegFPOPLog.cpp:10:26: error: dbstl_vector.h: No such file or directory
PeakSegFPOPLog.cpp: In function ‘int PeakSegFPOP_disk(char*, char*)’:
```

MacOS/clang++
```
* installing to library '/Library/Frameworks/R.framework/Versions/3.2/Resources/library'
* installing *source* package 'PeakSegDisk' ...
** libs
clang++ -std=c++11 -I/Library/Frameworks/R.framework/Resources/include -DNDEBUG  -I/usr/local/include -I/usr/local/include/freetype2 -I/opt/X11/include    -fPIC  -Wall -mtune=core2 -g -O2 -c PeakSegFPOPLog.cpp -o PeakSegFPOPLog.o
PeakSegFPOPLog.cpp:10:10: fatal error: 'dbstl_vector.h' file not found
#include <dbstl_vector.h>
         ^
1 error generated.
make: *** [PeakSegFPOPLog.o] Error 1
ERROR: compilation failed for package 'PeakSegDisk'
```

## Installing using a package manager

If you install BerkeleyDB STL to a standard directory, e.g. /usr/local, then you should be able to redo the package installation/compilation and everything should work fine. The easiest way to do this is with your system package manager, for example on Ubuntu the following commands install a C++ compiler and the BerkeleyDB STL development library.

```
sudo aptitude install build-essential libdb6.0++-dev libdb6.0-stl-dev

```

## Installing from source

Berkeley DB docs are here https://docs.oracle.com/cd/E17276_01/html/installation/build_win.html

If you don't have root, you may need to install BerkeleyDB STL to a non-standard directory, e.g. your home directory:
```
curl -OL http://download.oracle.com/berkeley-db/db-6.2.23.NC.tar.gz
tar xf db-6.2.23.NC.tar.gz
cd db-6.2.23.NC/build_unix
../dist/configure --prefix=$HOME --enable-stl
make
make install
```
windows: git bash. PATH has C:/Rtools/bin and C:/Rtools/mingw_64/bin
```
curl -OL http://download.oracle.com/berkeley-db/db-6.2.23.NC.tar.gz
tar -xf db-6.2.23.NC.tar.gz
cd db-6.2.23.NC/build_unix
../dist/configure --prefix=$HOME --enable-stl --enable-mingw
make SHELL=bash
make install
```
Without `SHELL=bash` I was getting
```
$ make
./libtool --mode=compile gcc -c -I. -I../src  -O3  ../src/mutex/mut_win32.c
make: /usr/bin/sh: Command not found
make: *** [Makefile:2501: mut_win32.lo] Error 127
```
Without `--enable-mingw` I was getting
```
$ ./libtool --mode=compile gcc -c -I. -I../src  -O3  ../src/mutex/mut_tas.c
libtool: compile:  gcc -c -I. -I../src -O3 ../src/mutex/mut_tas.c  -DDLL_EXPORT -DPIC -o .libs/mut_tas.o
In file included from ../src/mutex/mut_tas.c:11:0:
./db_int.h:45:21: fatal error: sys/uio.h: No such file or directory
 #include <sys/uio.h>
                     ^
compilation terminated.
```

Now I get
```
./libtool --mode=link gcc -avoid-version -no-undefined -O3  -rpath /c/Users/th798/lib  -o libdb-6.2.la mut_win32.lo  bt_compare.lo bt_compress.lo bt_conv.lo bt_curadj.lo bt_cursor.lo bt_delete.lo bt_method.lo bt_open.lo bt_put.lo bt_rec.lo bt_reclaim.lo bt_recno.lo bt_rsearch.lo bt_search.lo bt_split.lo bt_stat.lo bt_compact.lo bt_upgrade.lo btree_auto.lo hash.lo hash_auto.lo hash_compact.lo hash_conv.lo hash_dup.lo hash_meta.lo hash_method.lo hash_open.lo hash_page.lo hash_rec.lo hash_reclaim.lo hash_stat.lo hash_upgrade.lo hash_verify.lo heap.lo heap_auto.lo heap_backup.lo heap_conv.lo heap_method.lo heap_open.lo heap_rec.lo heap_reclaim.lo heap_stat.lo heap_upgrade.lo heap_verify.lo qam.lo qam_auto.lo qam_conv.lo qam_files.lo qam_method.lo qam_open.lo qam_rec.lo qam_stat.lo qam_upgrade.lo qam_verify.lo rep_automsg.lo rep_backup.lo rep_elect.lo rep_lease.lo rep_log.lo rep_method.lo rep_record.lo rep_region.lo rep_stat.lo rep_util.lo rep_verify.lo repmgr_stub.lo db_ovfl_vrfy.lo db_vrfy.lo db_vrfyutil.lo bt_verify.lo log_verify.lo log_verify_util.lo log_verify_int.lo log_verify_auto.lo  lock.lo lock_deadlock.lo lock_failchk.lo lock_id.lo lock_list.lo lock_method.lo lock_region.lo lock_stat.lo lock_timer.lo lock_util.lo mut_alloc.lo mut_failchk.lo mut_method.lo mut_region.lo mut_stat.lo  strsep.lo crypto_stub.lo blob_fileops.lo blob_page.lo blob_stream.lo blob_util.lo clock.lo crdel_auto.lo crdel_rec.lo db.lo db_am.lo db_auto.lo db_backup.lo db_byteorder.lo db_cam.lo db_cds.lo db_compact.lo db_compint.lo db_conv.lo db_copy.lo db_dispatch.lo db_dup.lo db_err.lo db_getlong.lo db_idspace.lo db_iface.lo db_join.lo db_log2.lo db_meta.lo db_method.lo db_open.lo db_overflow.lo db_pr.lo db_rec.lo db_reclaim.lo db_remove.lo db_rename.lo db_ret.lo db_setid.lo db_setlsn.lo db_slice.lo db_shash.lo db_sort_multiple.lo db_stati.lo db_truncate.lo db_upg.lo db_upg_opd.lo dbreg.lo dbreg_stat.lo dbreg_auto.lo dbreg_rec.lo dbreg_util.lo dbt.lo env_alloc.lo env_config.lo env_backup.lo env_failchk.lo env_file.lo env_globals.lo env_open.lo env_method.lo env_name.lo env_recover.lo env_region.lo env_register.lo env_sig.lo env_slice.lo env_stat.lo fileops_auto.lo fop_basic.lo fop_rec.lo fop_util.lo hash_func.lo hmac.lo log.lo log_archive.lo log_compare.lo log_debug.lo log_get.lo log_method.lo log_print.lo log_put.lo log_stat.lo mkpath.lo mp_alloc.lo mp_backup.lo mp_bh.lo mp_fget.lo mp_fmethod.lo mp_fopen.lo mp_fput.lo mp_fset.lo mp_method.lo mp_mvcc.lo mp_region.lo mp_register.lo mp_resize.lo mp_stat.lo mp_sync.lo mp_trickle.lo openflags.lo os_abort.lo os_abs.lo os_alloc.lo os_clock.lo os_cpu.lo os_ctime.lo os_config.lo os_dir.lo os_errno.lo os_fid.lo os_flock.lo os_fsync.lo os_getenv.lo os_handle.lo os_map.lo os_method.lo os_mkdir.lo os_open.lo os_path.lo os_pid.lo os_rename.lo os_rmdir.lo os_root.lo os_rpath.lo os_rw.lo os_seek.lo os_stack.lo os_stat.lo os_tmpdir.lo os_truncate.lo os_uid.lo os_unlink.lo os_yield.lo partition.lo seq_stat.lo sequence.lo sha1.lo snprintf.lo txn.lo txn_auto.lo txn_chkpt.lo txn_failchk.lo txn_method.lo txn_rec.lo txn_recover.lo txn_region.lo txn_stat.lo txn_util.lo xa.lo xa_map.lo zerofill.lo   \
	-lpthread

*** Warning: linker path does not have real file for library -lpthread.
*** I have the capability to make that library automatically link in when
*** you link to this library.  But I can only do this if you have a
*** shared version of the library, which you do not appear to have
*** because I did check the linker path looking for a file starting
*** with libpthread and none of the candidates passed a file format test
*** using a file magic. Last file checked: C:/Rtools/mingw_64/x86_64-w64-mingw32/lib/libpthread.a
*** The inter-library dependencies that have been dropped here will be
*** automatically added whenever a program is linked with this library
*** or is declared to -dlopen it.

*** Since this library must not contain undefined symbols,
*** because either the platform does not support them or
*** it was explicitly requested with -no-undefined,
*** libtool will only create a static version of it.
libtool: link: ar cru .libs/libdb-6.2.a  mut_win32.o bt_compare.o bt_compress.o bt_conv.o bt_curadj.o bt_cursor.o bt_delete.o bt_method.o bt_open.o bt_put.o bt_rec.o bt_reclaim.o bt_recno.o bt_rsearch.o bt_search.o bt_split.o bt_stat.o bt_compact.o bt_upgrade.o btree_auto.o hash.o hash_auto.o hash_compact.o hash_conv.o hash_dup.o hash_meta.o hash_method.o hash_open.o hash_page.o hash_rec.o hash_reclaim.o hash_stat.o hash_upgrade.o hash_verify.o heap.o heap_auto.o heap_backup.o heap_conv.o heap_method.o heap_open.o heap_rec.o heap_reclaim.o heap_stat.o heap_upgrade.o heap_verify.o qam.o qam_auto.o qam_conv.o qam_files.o qam_method.o qam_open.o qam_rec.o qam_stat.o qam_upgrade.o qam_verify.o rep_automsg.o rep_backup.o rep_elect.o rep_lease.o rep_log.o rep_method.o rep_record.o rep_region.o rep_stat.o rep_util.o rep_verify.o repmgr_stub.o db_ovfl_vrfy.o db_vrfy.o db_vrfyutil.o bt_verify.o log_verify.o log_verify_util.o log_verify_int.o log_verify_auto.o lock.o lock_deadlock.o lock_failchk.o lock_id.o lock_list.o lock_method.o lock_region.o lock_stat.o lock_timer.o lock_util.o mut_alloc.o mut_failchk.o mut_method.o mut_region.o mut_stat.o strsep.o crypto_stub.o blob_fileops.o blob_page.o blob_stream.o blob_util.o clock.o crdel_auto.o crdel_rec.o db.o db_am.o db_auto.o db_backup.o db_byteorder.o db_cam.o db_cds.o db_compact.o db_compint.o db_conv.o db_copy.o db_dispatch.o db_dup.o db_err.o db_getlong.o db_idspace.o db_iface.o db_join.o db_log2.o db_meta.o db_method.o db_open.o db_overflow.o db_pr.o db_rec.o db_reclaim.o db_remove.o db_rename.o db_ret.o db_setid.o db_setlsn.o db_slice.o db_shash.o db_sort_multiple.o db_stati.o db_truncate.o db_upg.o db_upg_opd.o dbreg.o dbreg_stat.o dbreg_auto.o dbreg_rec.o dbreg_util.o dbt.o env_alloc.o env_config.o env_backup.o env_failchk.o env_file.o env_globals.o env_open.o env_method.o env_name.o env_recover.o env_region.o env_register.o env_sig.o env_slice.o env_stat.o fileops_auto.o fop_basic.o fop_rec.o fop_util.o hash_func.o hmac.o log.o log_archive.o log_compare.o log_debug.o log_get.o log_method.o log_print.o log_put.o log_stat.o mkpath.o mp_alloc.o mp_backup.o mp_bh.o mp_fget.o mp_fmethod.o mp_fopen.o mp_fput.o mp_fset.o mp_method.o mp_mvcc.o mp_region.o mp_register.o mp_resize.o mp_stat.o mp_sync.o mp_trickle.o openflags.o os_abort.o os_abs.o os_alloc.o os_clock.o os_cpu.o os_ctime.o os_config.o os_dir.o os_errno.o os_fid.o os_flock.o os_fsync.o os_getenv.o os_handle.o os_map.o os_method.o os_mkdir.o os_open.o os_path.o os_pid.o os_rename.o os_rmdir.o os_root.o os_rpath.o os_rw.o os_seek.o os_stack.o os_stat.o os_tmpdir.o os_truncate.o os_uid.o os_unlink.o os_yield.o partition.o seq_stat.o sequence.o sha1.o snprintf.o txn.o txn_auto.o txn_chkpt.o txn_failchk.o txn_method.o txn_rec.o txn_recover.o txn_region.o txn_stat.o txn_util.o xa.o xa_map.o zerofill.o
libtool: link: ranlib .libs/libdb-6.2.a
libtool: link: ( cd ".libs" && rm -f "libdb-6.2.la" && cp -pR "../libdb-6.2.la" "libdb-6.2.la" )
rm -f libdb.a
ln -s .libs/libdb-6.2.a libdb.a
./libtool --mode=compile g++ -c -I. -I../src  -O3  ../lang/cxx/cxx_channel.cpp
libtool: compile:  g++ -c -I. -I../src -O3 ../lang/cxx/cxx_channel.cpp  -DDLL_EXPORT -DPIC -o .libs/cxx_channel.o
libtool: compile:  g++ -c -I. -I../src -O3 ../lang/cxx/cxx_channel.cpp -o cxx_channel.o >/dev/null 2>&1
./libtool --mode=compile g++ -c -I. -I../src  -O3  ../lang/cxx/cxx_db.cpp
libtool: compile:  g++ -c -I. -I../src -O3 ../lang/cxx/cxx_db.cpp  -DDLL_EXPORT -DPIC -o .libs/cxx_db.o
libtool: compile:  g++ -c -I. -I../src -O3 ../lang/cxx/cxx_db.cpp -o cxx_db.o >/dev/null 2>&1
./libtool --mode=compile g++ -c -I. -I../src  -O3  ../lang/cxx/cxx_dbc.cpp
libtool: compile:  g++ -c -I. -I../src -O3 ../lang/cxx/cxx_dbc.cpp  -DDLL_EXPORT -DPIC -o .libs/cxx_dbc.o
libtool: compile:  g++ -c -I. -I../src -O3 ../lang/cxx/cxx_dbc.cpp -o cxx_dbc.o >/dev/null 2>&1
./libtool --mode=compile g++ -c -I. -I../src  -O3  ../lang/cxx/cxx_dbstream.cpp
libtool: compile:  g++ -c -I. -I../src -O3 ../lang/cxx/cxx_dbstream.cpp  -DDLL_EXPORT -DPIC -o .libs/cxx_dbstream.o
libtool: compile:  g++ -c -I. -I../src -O3 ../lang/cxx/cxx_dbstream.cpp -o cxx_dbstream.o >/dev/null 2>&1
./libtool --mode=compile g++ -c -I. -I../src  -O3  ../lang/cxx/cxx_dbt.cpp
libtool: compile:  g++ -c -I. -I../src -O3 ../lang/cxx/cxx_dbt.cpp  -DDLL_EXPORT -DPIC -o .libs/cxx_dbt.o
libtool: compile:  g++ -c -I. -I../src -O3 ../lang/cxx/cxx_dbt.cpp -o cxx_dbt.o >/dev/null 2>&1
./libtool --mode=compile g++ -c -I. -I../src  -O3  ../lang/cxx/cxx_env.cpp
libtool: compile:  g++ -c -I. -I../src -O3 ../lang/cxx/cxx_env.cpp  -DDLL_EXPORT -DPIC -o .libs/cxx_env.o
libtool: compile:  g++ -c -I. -I../src -O3 ../lang/cxx/cxx_env.cpp -o cxx_env.o >/dev/null 2>&1
./libtool --mode=compile g++ -c -I. -I../src  -O3  ../lang/cxx/cxx_except.cpp
libtool: compile:  g++ -c -I. -I../src -O3 ../lang/cxx/cxx_except.cpp  -DDLL_EXPORT -DPIC -o .libs/cxx_except.o
libtool: compile:  g++ -c -I. -I../src -O3 ../lang/cxx/cxx_except.cpp -o cxx_except.o >/dev/null 2>&1
./libtool --mode=compile g++ -c -I. -I../src  -O3  ../lang/cxx/cxx_lock.cpp
libtool: compile:  g++ -c -I. -I../src -O3 ../lang/cxx/cxx_lock.cpp  -DDLL_EXPORT -DPIC -o .libs/cxx_lock.o
libtool: compile:  g++ -c -I. -I../src -O3 ../lang/cxx/cxx_lock.cpp -o cxx_lock.o >/dev/null 2>&1
./libtool --mode=compile g++ -c -I. -I../src  -O3  ../lang/cxx/cxx_logc.cpp
libtool: compile:  g++ -c -I. -I../src -O3 ../lang/cxx/cxx_logc.cpp  -DDLL_EXPORT -DPIC -o .libs/cxx_logc.o
libtool: compile:  g++ -c -I. -I../src -O3 ../lang/cxx/cxx_logc.cpp -o cxx_logc.o >/dev/null 2>&1
./libtool --mode=compile g++ -c -I. -I../src  -O3  ../lang/cxx/cxx_mpool.cpp
libtool: compile:  g++ -c -I. -I../src -O3 ../lang/cxx/cxx_mpool.cpp  -DDLL_EXPORT -DPIC -o .libs/cxx_mpool.o
libtool: compile:  g++ -c -I. -I../src -O3 ../lang/cxx/cxx_mpool.cpp -o cxx_mpool.o >/dev/null 2>&1
./libtool --mode=compile g++ -c -I. -I../src  -O3  ../lang/cxx/cxx_multi.cpp
libtool: compile:  g++ -c -I. -I../src -O3 ../lang/cxx/cxx_multi.cpp  -DDLL_EXPORT -DPIC -o .libs/cxx_multi.o
libtool: compile:  g++ -c -I. -I../src -O3 ../lang/cxx/cxx_multi.cpp -o cxx_multi.o >/dev/null 2>&1
./libtool --mode=compile g++ -c -I. -I../src  -O3  ../lang/cxx/cxx_rid.cpp
libtool: compile:  g++ -c -I. -I../src -O3 ../lang/cxx/cxx_rid.cpp  -DDLL_EXPORT -DPIC -o .libs/cxx_rid.o
libtool: compile:  g++ -c -I. -I../src -O3 ../lang/cxx/cxx_rid.cpp -o cxx_rid.o >/dev/null 2>&1
./libtool --mode=compile g++ -c -I. -I../src  -O3  ../lang/cxx/cxx_seq.cpp
libtool: compile:  g++ -c -I. -I../src -O3 ../lang/cxx/cxx_seq.cpp  -DDLL_EXPORT -DPIC -o .libs/cxx_seq.o
libtool: compile:  g++ -c -I. -I../src -O3 ../lang/cxx/cxx_seq.cpp -o cxx_seq.o >/dev/null 2>&1
./libtool --mode=compile g++ -c -I. -I../src  -O3  ../lang/cxx/cxx_site.cpp
libtool: compile:  g++ -c -I. -I../src -O3 ../lang/cxx/cxx_site.cpp  -DDLL_EXPORT -DPIC -o .libs/cxx_site.o
libtool: compile:  g++ -c -I. -I../src -O3 ../lang/cxx/cxx_site.cpp -o cxx_site.o >/dev/null 2>&1
./libtool --mode=compile g++ -c -I. -I../src  -O3  ../lang/cxx/cxx_txn.cpp
libtool: compile:  g++ -c -I. -I../src -O3 ../lang/cxx/cxx_txn.cpp  -DDLL_EXPORT -DPIC -o .libs/cxx_txn.o
libtool: compile:  g++ -c -I. -I../src -O3 ../lang/cxx/cxx_txn.cpp -o cxx_txn.o >/dev/null 2>&1
./libtool --mode=link g++ -avoid-version -no-undefined -O3  -rpath /c/Users/th798/lib  \
    -o libdb_cxx-6.2.la cxx_channel.lo cxx_db.lo cxx_dbc.lo cxx_dbstream.lo cxx_dbt.lo cxx_env.lo cxx_except.lo cxx_lock.lo cxx_logc.lo cxx_mpool.lo cxx_multi.lo cxx_rid.lo cxx_seq.lo cxx_site.lo cxx_txn.lo mut_win32.lo  bt_compare.lo bt_compress.lo bt_conv.lo bt_curadj.lo bt_cursor.lo bt_delete.lo bt_method.lo bt_open.lo bt_put.lo bt_rec.lo bt_reclaim.lo bt_recno.lo bt_rsearch.lo bt_search.lo bt_split.lo bt_stat.lo bt_compact.lo bt_upgrade.lo btree_auto.lo hash.lo hash_auto.lo hash_compact.lo hash_conv.lo hash_dup.lo hash_meta.lo hash_method.lo hash_open.lo hash_page.lo hash_rec.lo hash_reclaim.lo hash_stat.lo hash_upgrade.lo hash_verify.lo heap.lo heap_auto.lo heap_backup.lo heap_conv.lo heap_method.lo heap_open.lo heap_rec.lo heap_reclaim.lo heap_stat.lo heap_upgrade.lo heap_verify.lo qam.lo qam_auto.lo qam_conv.lo qam_files.lo qam_method.lo qam_open.lo qam_rec.lo qam_stat.lo qam_upgrade.lo qam_verify.lo rep_automsg.lo rep_backup.lo rep_elect.lo rep_lease.lo rep_log.lo rep_method.lo rep_record.lo rep_region.lo rep_stat.lo rep_util.lo rep_verify.lo repmgr_stub.lo db_ovfl_vrfy.lo db_vrfy.lo db_vrfyutil.lo bt_verify.lo log_verify.lo log_verify_util.lo log_verify_int.lo log_verify_auto.lo  lock.lo lock_deadlock.lo lock_failchk.lo lock_id.lo lock_list.lo lock_method.lo lock_region.lo lock_stat.lo lock_timer.lo lock_util.lo mut_alloc.lo mut_failchk.lo mut_method.lo mut_region.lo mut_stat.lo  strsep.lo crypto_stub.lo blob_fileops.lo blob_page.lo blob_stream.lo blob_util.lo clock.lo crdel_auto.lo crdel_rec.lo db.lo db_am.lo db_auto.lo db_backup.lo db_byteorder.lo db_cam.lo db_cds.lo db_compact.lo db_compint.lo db_conv.lo db_copy.lo db_dispatch.lo db_dup.lo db_err.lo db_getlong.lo db_idspace.lo db_iface.lo db_join.lo db_log2.lo db_meta.lo db_method.lo db_open.lo db_overflow.lo db_pr.lo db_rec.lo db_reclaim.lo db_remove.lo db_rename.lo db_ret.lo db_setid.lo db_setlsn.lo db_slice.lo db_shash.lo db_sort_multiple.lo db_stati.lo db_truncate.lo db_upg.lo db_upg_opd.lo dbreg.lo dbreg_stat.lo dbreg_auto.lo dbreg_rec.lo dbreg_util.lo dbt.lo env_alloc.lo env_config.lo env_backup.lo env_failchk.lo env_file.lo env_globals.lo env_open.lo env_method.lo env_name.lo env_recover.lo env_region.lo env_register.lo env_sig.lo env_slice.lo env_stat.lo fileops_auto.lo fop_basic.lo fop_rec.lo fop_util.lo hash_func.lo hmac.lo log.lo log_archive.lo log_compare.lo log_debug.lo log_get.lo log_method.lo log_print.lo log_put.lo log_stat.lo mkpath.lo mp_alloc.lo mp_backup.lo mp_bh.lo mp_fget.lo mp_fmethod.lo mp_fopen.lo mp_fput.lo mp_fset.lo mp_method.lo mp_mvcc.lo mp_region.lo mp_register.lo mp_resize.lo mp_stat.lo mp_sync.lo mp_trickle.lo openflags.lo os_abort.lo os_abs.lo os_alloc.lo os_clock.lo os_cpu.lo os_ctime.lo os_config.lo os_dir.lo os_errno.lo os_fid.lo os_flock.lo os_fsync.lo os_getenv.lo os_handle.lo os_map.lo os_method.lo os_mkdir.lo os_open.lo os_path.lo os_pid.lo os_rename.lo os_rmdir.lo os_root.lo os_rpath.lo os_rw.lo os_seek.lo os_stack.lo os_stat.lo os_tmpdir.lo os_truncate.lo os_uid.lo os_unlink.lo os_yield.lo partition.lo seq_stat.lo sequence.lo sha1.lo snprintf.lo txn.lo txn_auto.lo txn_chkpt.lo txn_failchk.lo txn_method.lo txn_rec.lo txn_recover.lo txn_region.lo txn_stat.lo txn_util.lo xa.lo xa_map.lo zerofill.lo   -lpthread
libtool: link: g++ -shared -nostdlib C:/Rtools/mingw_64/bin/../lib/gcc/x86_64-w64-mingw32/4.9.3/../../../../x86_64-w64-mingw32/lib/../lib/dllcrt2.o C:/Rtools/mingw_64/bin/../lib/gcc/x86_64-w64-mingw32/4.9.3/../../../../x86_64-w64-mingw32/lib/../lib/crtbegin.o  .libs/cxx_channel.o .libs/cxx_db.o .libs/cxx_dbc.o .libs/cxx_dbstream.o .libs/cxx_dbt.o .libs/cxx_env.o .libs/cxx_except.o .libs/cxx_lock.o .libs/cxx_logc.o .libs/cxx_mpool.o .libs/cxx_multi.o .libs/cxx_rid.o .libs/cxx_seq.o .libs/cxx_site.o .libs/cxx_txn.o .libs/mut_win32.o .libs/bt_compare.o .libs/bt_compress.o .libs/bt_conv.o .libs/bt_curadj.o .libs/bt_cursor.o .libs/bt_delete.o .libs/bt_method.o .libs/bt_open.o .libs/bt_put.o .libs/bt_rec.o .libs/bt_reclaim.o .libs/bt_recno.o .libs/bt_rsearch.o .libs/bt_search.o .libs/bt_split.o .libs/bt_stat.o .libs/bt_compact.o .libs/bt_upgrade.o .libs/btree_auto.o .libs/hash.o .libs/hash_auto.o .libs/hash_compact.o .libs/hash_conv.o .libs/hash_dup.o .libs/hash_meta.o .libs/hash_method.o .libs/hash_open.o .libs/hash_page.o .libs/hash_rec.o .libs/hash_reclaim.o .libs/hash_stat.o .libs/hash_upgrade.o .libs/hash_verify.o .libs/heap.o .libs/heap_auto.o .libs/heap_backup.o .libs/heap_conv.o .libs/heap_method.o .libs/heap_open.o .libs/heap_rec.o .libs/heap_reclaim.o .libs/heap_stat.o .libs/heap_upgrade.o .libs/heap_verify.o .libs/qam.o .libs/qam_auto.o .libs/qam_conv.o .libs/qam_files.o .libs/qam_method.o .libs/qam_open.o .libs/qam_rec.o .libs/qam_stat.o .libs/qam_upgrade.o .libs/qam_verify.o .libs/rep_automsg.o .libs/rep_backup.o .libs/rep_elect.o .libs/rep_lease.o .libs/rep_log.o .libs/rep_method.o .libs/rep_record.o .libs/rep_region.o .libs/rep_stat.o .libs/rep_util.o .libs/rep_verify.o .libs/repmgr_stub.o .libs/db_ovfl_vrfy.o .libs/db_vrfy.o .libs/db_vrfyutil.o .libs/bt_verify.o .libs/log_verify.o .libs/log_verify_util.o .libs/log_verify_int.o .libs/log_verify_auto.o .libs/lock.o .libs/lock_deadlock.o .libs/lock_failchk.o .libs/lock_id.o .libs/lock_list.o .libs/lock_method.o .libs/lock_region.o .libs/lock_stat.o .libs/lock_timer.o .libs/lock_util.o .libs/mut_alloc.o .libs/mut_failchk.o .libs/mut_method.o .libs/mut_region.o .libs/mut_stat.o .libs/strsep.o .libs/crypto_stub.o .libs/blob_fileops.o .libs/blob_page.o .libs/blob_stream.o .libs/blob_util.o .libs/clock.o .libs/crdel_auto.o .libs/crdel_rec.o .libs/db.o .libs/db_am.o .libs/db_auto.o .libs/db_backup.o .libs/db_byteorder.o .libs/db_cam.o .libs/db_cds.o .libs/db_compact.o .libs/db_compint.o .libs/db_conv.o .libs/db_copy.o .libs/db_dispatch.o .libs/db_dup.o .libs/db_err.o .libs/db_getlong.o .libs/db_idspace.o .libs/db_iface.o .libs/db_join.o .libs/db_log2.o .libs/db_meta.o .libs/db_method.o .libs/db_open.o .libs/db_overflow.o .libs/db_pr.o .libs/db_rec.o .libs/db_reclaim.o .libs/db_remove.o .libs/db_rename.o .libs/db_ret.o .libs/db_setid.o .libs/db_setlsn.o .libs/db_slice.o .libs/db_shash.o .libs/db_sort_multiple.o .libs/db_stati.o .libs/db_truncate.o .libs/db_upg.o .libs/db_upg_opd.o .libs/dbreg.o .libs/dbreg_stat.o .libs/dbreg_auto.o .libs/dbreg_rec.o .libs/dbreg_util.o .libs/dbt.o .libs/env_alloc.o .libs/env_config.o .libs/env_backup.o .libs/env_failchk.o .libs/env_file.o .libs/env_globals.o .libs/env_open.o .libs/env_method.o .libs/env_name.o .libs/env_recover.o .libs/env_region.o .libs/env_register.o .libs/env_sig.o .libs/env_slice.o .libs/env_stat.o .libs/fileops_auto.o .libs/fop_basic.o .libs/fop_rec.o .libs/fop_util.o .libs/hash_func.o .libs/hmac.o .libs/log.o .libs/log_archive.o .libs/log_compare.o .libs/log_debug.o .libs/log_get.o .libs/log_method.o .libs/log_print.o .libs/log_put.o .libs/log_stat.o .libs/mkpath.o .libs/mp_alloc.o .libs/mp_backup.o .libs/mp_bh.o .libs/mp_fget.o .libs/mp_fmethod.o .libs/mp_fopen.o .libs/mp_fput.o .libs/mp_fset.o .libs/mp_method.o .libs/mp_mvcc.o .libs/mp_region.o .libs/mp_register.o .libs/mp_resize.o .libs/mp_stat.o .libs/mp_sync.o .libs/mp_trickle.o .libs/openflags.o .libs/os_abort.o .libs/os_abs.o .libs/os_alloc.o .libs/os_clock.o .libs/os_cpu.o .libs/os_ctime.o .libs/os_config.o .libs/os_dir.o .libs/os_errno.o .libs/os_fid.o .libs/os_flock.o .libs/os_fsync.o .libs/os_getenv.o .libs/os_handle.o .libs/os_map.o .libs/os_method.o .libs/os_mkdir.o .libs/os_open.o .libs/os_path.o .libs/os_pid.o .libs/os_rename.o .libs/os_rmdir.o .libs/os_root.o .libs/os_rpath.o .libs/os_rw.o .libs/os_seek.o .libs/os_stack.o .libs/os_stat.o .libs/os_tmpdir.o .libs/os_truncate.o .libs/os_uid.o .libs/os_unlink.o .libs/os_yield.o .libs/partition.o .libs/seq_stat.o .libs/sequence.o .libs/sha1.o .libs/snprintf.o .libs/txn.o .libs/txn_auto.o .libs/txn_chkpt.o .libs/txn_failchk.o .libs/txn_method.o .libs/txn_rec.o .libs/txn_recover.o .libs/txn_region.o .libs/txn_stat.o .libs/txn_util.o .libs/xa.o .libs/xa_map.o .libs/zerofill.o   -lpthread -LC:/Rtools/mingw_64/bin/../lib/gcc/x86_64-w64-mingw32/4.9.3 -LC:/Rtools/mingw_64/bin/../lib/gcc -LC:/Rtools/mingw_64/bin/../lib/gcc/x86_64-w64-mingw32/4.9.3/../../../../x86_64-w64-mingw32/lib/../lib -LC:/Rtools/mingw_64/bin/../lib/gcc/x86_64-w64-mingw32/4.9.3/../../../../lib -LC:/Rtools/mingw_64/bin/../lib/gcc/x86_64-w64-mingw32/4.9.3/../../../../x86_64-w64-mingw32/lib -LC:/Rtools/mingw_64/bin/../lib/gcc/x86_64-w64-mingw32/4.9.3/../../.. -lstdc++ -lmingw32 -lgcc -lmoldname -lmingwex -lmsvcrt -lpthread -ladvapi32 -lshell32 -luser32 -lkernel32 -liconv -lmingw32 -lgcc -lmoldname -lmingwex -lmsvcrt C:/Rtools/mingw_64/bin/../lib/gcc/x86_64-w64-mingw32/4.9.3/../../../../x86_64-w64-mingw32/lib/../lib/crtend.o  -O3   -o .libs/libdb_cxx-6.2.dll -Wl,--enable-auto-image-base -Xlinker --out-implib -Xlinker .libs/libdb_cxx-6.2.dll.a
.libs/os_pid.o:os_pid.c:(.text+0x23): undefined reference to `__imp_pthread_self'
collect2.exe: error: ld returned 1 exit status
make[2]: *** [Makefile:938: libdb_cxx-6.2.la] Error 1
make[2]: Leaving directory '/Users/th798/src/db-6.2.23.NC/build_unix'
```

Now trying to install mingw.org with pakages msys-base-bin mingw32-gcc-g++-bin mingw32-base-bin. Added C:\mingw\bin and C:\mingw\msys\1.0\bin to the PATH, removed Rtools from the PATH. configure works. make gives error:

```
libtool: compile:  gcc -c -I. -I../src -O3 ../src/os_windows/os_stat.c  -DDLL_EXPORT -DPIC -o .libs/os_stat.o
../src/os_windows/os_stat.c: In function '__os_get_cluster_size':
../src/os_windows/os_stat.c:71:13: warning: implicit declaration of function '_tcsclen' [-Wimplicit-function-declaration]
  name_len = _tcsclen(name_buffer);
             ^~~~~~~~
libtool: compile:  gcc -c -I. -I../src -O3 ../src/os_windows/os_stat.c -o os_stat.o >/dev/null 2>&1
./libtool --mode=compile gcc -c -I. -I../src  -O3  ../src/os/os_tmpdir.c
libtool: compile:  gcc -c -I. -I../src -O3 ../src/os/os_tmpdir.c  -DDLL_EXPORT -DPIC -o .libs/os_tmpdir.o
libtool: compile:  gcc -c -I. -I../src -O3 ../src/os/os_tmpdir.c -o os_tmpdir.o >/dev/null 2>&1
./libtool --mode=compile gcc -c -I. -I../src  -O3  ../src/os_windows/os_truncate.c
libtool: compile:  gcc -c -I. -I../src -O3 ../src/os_windows/os_truncate.c  -DDLL_EXPORT -DPIC -o .libs/os_truncate.o
libtool: compile:  gcc -c -I. -I../src -O3 ../src/os_windows/os_truncate.c -o os_truncate.o >/dev/null 2>&1
./libtool --mode=compile gcc -c -I. -I../src  -O3  ../src/os/os_uid.c
libtool: compile:  gcc -c -I. -I../src -O3 ../src/os/os_uid.c  -DDLL_EXPORT -DPIC -o .libs/os_uid.o
libtool: compile:  gcc -c -I. -I../src -O3 ../src/os/os_uid.c -o os_uid.o >/dev/null 2>&1
./libtool --mode=compile gcc -c -I. -I../src  -O3  ../src/os_windows/os_unlink.c
libtool: compile:  gcc -c -I. -I../src -O3 ../src/os_windows/os_unlink.c  -DDLL_EXPORT -DPIC -o .libs/os_unlink.o
libtool: compile:  gcc -c -I. -I../src -O3 ../src/os_windows/os_unlink.c -o os_unlink.o >/dev/null 2>&1
./libtool --mode=compile gcc -c -I. -I../src  -O3  ../src/os_windows/os_yield.c
libtool: compile:  gcc -c -I. -I../src -O3 ../src/os_windows/os_yield.c  -DDLL_EXPORT -DPIC -o .libs/os_yield.o
libtool: compile:  gcc -c -I. -I../src -O3 ../src/os_windows/os_yield.c -o os_yield.o >/dev/null 2>&1
./libtool --mode=compile gcc -c -I. -I../src  -O3  ../src/db/partition.c
libtool: compile:  gcc -c -I. -I../src -O3 ../src/db/partition.c  -DDLL_EXPORT -DPIC -o .libs/partition.o
libtool: compile:  gcc -c -I. -I../src -O3 ../src/db/partition.c -o partition.o >/dev/null 2>&1
./libtool --mode=compile gcc -c -I. -I../src  -O3  ../src/sequence/seq_stat.c
libtool: compile:  gcc -c -I. -I../src -O3 ../src/sequence/seq_stat.c  -DDLL_EXPORT -DPIC -o .libs/seq_stat.o
libtool: compile:  gcc -c -I. -I../src -O3 ../src/sequence/seq_stat.c -o seq_stat.o >/dev/null 2>&1
./libtool --mode=compile gcc -c -I. -I../src  -O3  ../src/sequence/sequence.c
libtool: compile:  gcc -c -I. -I../src -O3 ../src/sequence/sequence.c  -DDLL_EXPORT -DPIC -o .libs/sequence.o
libtool: compile:  gcc -c -I. -I../src -O3 ../src/sequence/sequence.c -o sequence.o >/dev/null 2>&1
./libtool --mode=compile gcc -c -I. -I../src  -O3  ../src/hmac/sha1.c
libtool: compile:  gcc -c -I. -I../src -O3 ../src/hmac/sha1.c  -DDLL_EXPORT -DPIC -o .libs/sha1.o
libtool: compile:  gcc -c -I. -I../src -O3 ../src/hmac/sha1.c -o sha1.o >/dev/null 2>&1
./libtool --mode=compile gcc -c -I. -I../src  -O3  ../src/clib/snprintf.c
libtool: compile:  gcc -c -I. -I../src -O3 ../src/clib/snprintf.c  -DDLL_EXPORT -DPIC -o .libs/snprintf.o
libtool: compile:  gcc -c -I. -I../src -O3 ../src/clib/snprintf.c -o snprintf.o >/dev/null 2>&1
./libtool --mode=compile gcc -c -I. -I../src  -O3  ../src/txn/txn.c
libtool: compile:  gcc -c -I. -I../src -O3 ../src/txn/txn.c  -DDLL_EXPORT -DPIC -o .libs/txn.o
libtool: compile:  gcc -c -I. -I../src -O3 ../src/txn/txn.c -o txn.o >/dev/null 2>&1
./libtool --mode=compile gcc -c -I. -I../src  -O3  ../src/txn/txn_auto.c
libtool: compile:  gcc -c -I. -I../src -O3 ../src/txn/txn_auto.c  -DDLL_EXPORT -DPIC -o .libs/txn_auto.o
libtool: compile:  gcc -c -I. -I../src -O3 ../src/txn/txn_auto.c -o txn_auto.o >/dev/null 2>&1
./libtool --mode=compile gcc -c -I. -I../src  -O3  ../src/txn/txn_chkpt.c
libtool: compile:  gcc -c -I. -I../src -O3 ../src/txn/txn_chkpt.c  -DDLL_EXPORT -DPIC -o .libs/txn_chkpt.o
libtool: compile:  gcc -c -I. -I../src -O3 ../src/txn/txn_chkpt.c -o txn_chkpt.o >/dev/null 2>&1
./libtool --mode=compile gcc -c -I. -I../src  -O3  ../src/txn/txn_failchk.c
libtool: compile:  gcc -c -I. -I../src -O3 ../src/txn/txn_failchk.c  -DDLL_EXPORT -DPIC -o .libs/txn_failchk.o
libtool: compile:  gcc -c -I. -I../src -O3 ../src/txn/txn_failchk.c -o txn_failchk.o >/dev/null 2>&1
./libtool --mode=compile gcc -c -I. -I../src  -O3  ../src/txn/txn_method.c
libtool: compile:  gcc -c -I. -I../src -O3 ../src/txn/txn_method.c  -DDLL_EXPORT -DPIC -o .libs/txn_method.o
libtool: compile:  gcc -c -I. -I../src -O3 ../src/txn/txn_method.c -o txn_method.o >/dev/null 2>&1
./libtool --mode=compile gcc -c -I. -I../src  -O3  ../src/txn/txn_rec.c
libtool: compile:  gcc -c -I. -I../src -O3 ../src/txn/txn_rec.c  -DDLL_EXPORT -DPIC -o .libs/txn_rec.o
libtool: compile:  gcc -c -I. -I../src -O3 ../src/txn/txn_rec.c -o txn_rec.o >/dev/null 2>&1
./libtool --mode=compile gcc -c -I. -I../src  -O3  ../src/txn/txn_recover.c
libtool: compile:  gcc -c -I. -I../src -O3 ../src/txn/txn_recover.c  -DDLL_EXPORT -DPIC -o .libs/txn_recover.o
libtool: compile:  gcc -c -I. -I../src -O3 ../src/txn/txn_recover.c -o txn_recover.o >/dev/null 2>&1
./libtool --mode=compile gcc -c -I. -I../src  -O3  ../src/txn/txn_region.c
libtool: compile:  gcc -c -I. -I../src -O3 ../src/txn/txn_region.c  -DDLL_EXPORT -DPIC -o .libs/txn_region.o
libtool: compile:  gcc -c -I. -I../src -O3 ../src/txn/txn_region.c -o txn_region.o >/dev/null 2>&1
./libtool --mode=compile gcc -c -I. -I../src  -O3  ../src/txn/txn_stat.c
libtool: compile:  gcc -c -I. -I../src -O3 ../src/txn/txn_stat.c  -DDLL_EXPORT -DPIC -o .libs/txn_stat.o
libtool: compile:  gcc -c -I. -I../src -O3 ../src/txn/txn_stat.c -o txn_stat.o >/dev/null 2>&1
./libtool --mode=compile gcc -c -I. -I../src  -O3  ../src/txn/txn_util.c
libtool: compile:  gcc -c -I. -I../src -O3 ../src/txn/txn_util.c  -DDLL_EXPORT -DPIC -o .libs/txn_util.o
libtool: compile:  gcc -c -I. -I../src -O3 ../src/txn/txn_util.c -o txn_util.o >/dev/null 2>&1
./libtool --mode=compile gcc -c -I. -I../src  -O3  ../src/xa/xa.c
libtool: compile:  gcc -c -I. -I../src -O3 ../src/xa/xa.c  -DDLL_EXPORT -DPIC -o .libs/xa.o
libtool: compile:  gcc -c -I. -I../src -O3 ../src/xa/xa.c -o xa.o >/dev/null 2>&1
./libtool --mode=compile gcc -c -I. -I../src  -O3  ../src/xa/xa_map.c
libtool: compile:  gcc -c -I. -I../src -O3 ../src/xa/xa_map.c  -DDLL_EXPORT -DPIC -o .libs/xa_map.o
libtool: compile:  gcc -c -I. -I../src -O3 ../src/xa/xa_map.c -o xa_map.o >/dev/null 2>&1
./libtool --mode=compile gcc -c -I. -I../src  -O3  ../src/common/zerofill.c
libtool: compile:  gcc -c -I. -I../src -O3 ../src/common/zerofill.c  -DDLL_EXPORT -DPIC -o .libs/zerofill.o
libtool: compile:  gcc -c -I. -I../src -O3 ../src/common/zerofill.c -o zerofill.o >/dev/null 2>&1
./libtool --mode=link gcc -avoid-version -no-undefined -O3  -rpath /c/Users/th798/lib  -o libdb-6.2.la mut_win32.lo  bt_compare.lo bt_compress.lo bt_conv.lo bt_curadj.lo bt_cursor.lo bt_delete.lo bt_method.lo bt_open.lo bt_put.lo bt_rec.lo bt_reclaim.lo bt_recno.lo bt_rsearch.lo bt_search.lo bt_split.lo bt_stat.lo bt_compact.lo bt_upgrade.lo btree_auto.lo hash.lo hash_auto.lo hash_compact.lo hash_conv.lo hash_dup.lo hash_meta.lo hash_method.lo hash_open.lo hash_page.lo hash_rec.lo hash_reclaim.lo hash_stat.lo hash_upgrade.lo hash_verify.lo heap.lo heap_auto.lo heap_backup.lo heap_conv.lo heap_method.lo heap_open.lo heap_rec.lo heap_reclaim.lo heap_stat.lo heap_upgrade.lo heap_verify.lo qam.lo qam_auto.lo qam_conv.lo qam_files.lo qam_method.lo qam_open.lo qam_rec.lo qam_stat.lo qam_upgrade.lo qam_verify.lo rep_automsg.lo rep_backup.lo rep_elect.lo rep_lease.lo rep_log.lo rep_method.lo rep_record.lo rep_region.lo rep_stat.lo rep_util.lo rep_verify.lo repmgr_stub.lo db_ovfl_vrfy.lo db_vrfy.lo db_vrfyutil.lo bt_verify.lo log_verify.lo log_verify_util.lo log_verify_int.lo log_verify_auto.lo  lock.lo lock_deadlock.lo lock_failchk.lo lock_id.lo lock_list.lo lock_method.lo lock_region.lo lock_stat.lo lock_timer.lo lock_util.lo mut_alloc.lo mut_failchk.lo mut_method.lo mut_region.lo mut_stat.lo  strsep.lo crypto_stub.lo blob_fileops.lo blob_page.lo blob_stream.lo blob_util.lo clock.lo crdel_auto.lo crdel_rec.lo db.lo db_am.lo db_auto.lo db_backup.lo db_byteorder.lo db_cam.lo db_cds.lo db_compact.lo db_compint.lo db_conv.lo db_copy.lo db_dispatch.lo db_dup.lo db_err.lo db_getlong.lo db_idspace.lo db_iface.lo db_join.lo db_log2.lo db_meta.lo db_method.lo db_open.lo db_overflow.lo db_pr.lo db_rec.lo db_reclaim.lo db_remove.lo db_rename.lo db_ret.lo db_setid.lo db_setlsn.lo db_slice.lo db_shash.lo db_sort_multiple.lo db_stati.lo db_truncate.lo db_upg.lo db_upg_opd.lo dbreg.lo dbreg_stat.lo dbreg_auto.lo dbreg_rec.lo dbreg_util.lo dbt.lo env_alloc.lo env_config.lo env_backup.lo env_failchk.lo env_file.lo env_globals.lo env_open.lo env_method.lo env_name.lo env_recover.lo env_region.lo env_register.lo env_sig.lo env_slice.lo env_stat.lo fileops_auto.lo fop_basic.lo fop_rec.lo fop_util.lo hash_func.lo hmac.lo log.lo log_archive.lo log_compare.lo log_debug.lo log_get.lo log_method.lo log_print.lo log_put.lo log_stat.lo mkpath.lo mp_alloc.lo mp_backup.lo mp_bh.lo mp_fget.lo mp_fmethod.lo mp_fopen.lo mp_fput.lo mp_fset.lo mp_method.lo mp_mvcc.lo mp_region.lo mp_register.lo mp_resize.lo mp_stat.lo mp_sync.lo mp_trickle.lo openflags.lo os_abort.lo os_abs.lo os_alloc.lo os_clock.lo os_cpu.lo os_ctime.lo os_config.lo os_dir.lo os_errno.lo os_fid.lo os_flock.lo os_fsync.lo os_getenv.lo os_handle.lo os_map.lo os_method.lo os_mkdir.lo os_open.lo os_path.lo os_pid.lo os_rename.lo os_rmdir.lo os_root.lo os_rpath.lo os_rw.lo os_seek.lo os_stack.lo os_stat.lo os_tmpdir.lo os_truncate.lo os_uid.lo os_unlink.lo os_yield.lo partition.lo seq_stat.lo sequence.lo sha1.lo snprintf.lo txn.lo txn_auto.lo txn_chkpt.lo txn_failchk.lo txn_method.lo txn_rec.lo txn_recover.lo txn_region.lo txn_stat.lo txn_util.lo xa.lo xa_map.lo zerofill.lo   \
		
libtool: link: gcc -shared  .libs/mut_win32.o .libs/bt_compare.o .libs/bt_compress.o .libs/bt_conv.o .libs/bt_curadj.o .libs/bt_cursor.o .libs/bt_delete.o .libs/bt_method.o .libs/bt_open.o .libs/bt_put.o .libs/bt_rec.o .libs/bt_reclaim.o .libs/bt_recno.o .libs/bt_rsearch.o .libs/bt_search.o .libs/bt_split.o .libs/bt_stat.o .libs/bt_compact.o .libs/bt_upgrade.o .libs/btree_auto.o .libs/hash.o .libs/hash_auto.o .libs/hash_compact.o .libs/hash_conv.o .libs/hash_dup.o .libs/hash_meta.o .libs/hash_method.o .libs/hash_open.o .libs/hash_page.o .libs/hash_rec.o .libs/hash_reclaim.o .libs/hash_stat.o .libs/hash_upgrade.o .libs/hash_verify.o .libs/heap.o .libs/heap_auto.o .libs/heap_backup.o .libs/heap_conv.o .libs/heap_method.o .libs/heap_open.o .libs/heap_rec.o .libs/heap_reclaim.o .libs/heap_stat.o .libs/heap_upgrade.o .libs/heap_verify.o .libs/qam.o .libs/qam_auto.o .libs/qam_conv.o .libs/qam_files.o .libs/qam_method.o .libs/qam_open.o .libs/qam_rec.o .libs/qam_stat.o .libs/qam_upgrade.o .libs/qam_verify.o .libs/rep_automsg.o .libs/rep_backup.o .libs/rep_elect.o .libs/rep_lease.o .libs/rep_log.o .libs/rep_method.o .libs/rep_record.o .libs/rep_region.o .libs/rep_stat.o .libs/rep_util.o .libs/rep_verify.o .libs/repmgr_stub.o .libs/db_ovfl_vrfy.o .libs/db_vrfy.o .libs/db_vrfyutil.o .libs/bt_verify.o .libs/log_verify.o .libs/log_verify_util.o .libs/log_verify_int.o .libs/log_verify_auto.o .libs/lock.o .libs/lock_deadlock.o .libs/lock_failchk.o .libs/lock_id.o .libs/lock_list.o .libs/lock_method.o .libs/lock_region.o .libs/lock_stat.o .libs/lock_timer.o .libs/lock_util.o .libs/mut_alloc.o .libs/mut_failchk.o .libs/mut_method.o .libs/mut_region.o .libs/mut_stat.o .libs/strsep.o .libs/crypto_stub.o .libs/blob_fileops.o .libs/blob_page.o .libs/blob_stream.o .libs/blob_util.o .libs/clock.o .libs/crdel_auto.o .libs/crdel_rec.o .libs/db.o .libs/db_am.o .libs/db_auto.o .libs/db_backup.o .libs/db_byteorder.o .libs/db_cam.o .libs/db_cds.o .libs/db_compact.o .libs/db_compint.o .libs/db_conv.o .libs/db_copy.o .libs/db_dispatch.o .libs/db_dup.o .libs/db_err.o .libs/db_getlong.o .libs/db_idspace.o .libs/db_iface.o .libs/db_join.o .libs/db_log2.o .libs/db_meta.o .libs/db_method.o .libs/db_open.o .libs/db_overflow.o .libs/db_pr.o .libs/db_rec.o .libs/db_reclaim.o .libs/db_remove.o .libs/db_rename.o .libs/db_ret.o .libs/db_setid.o .libs/db_setlsn.o .libs/db_slice.o .libs/db_shash.o .libs/db_sort_multiple.o .libs/db_stati.o .libs/db_truncate.o .libs/db_upg.o .libs/db_upg_opd.o .libs/dbreg.o .libs/dbreg_stat.o .libs/dbreg_auto.o .libs/dbreg_rec.o .libs/dbreg_util.o .libs/dbt.o .libs/env_alloc.o .libs/env_config.o .libs/env_backup.o .libs/env_failchk.o .libs/env_file.o .libs/env_globals.o .libs/env_open.o .libs/env_method.o .libs/env_name.o .libs/env_recover.o .libs/env_region.o .libs/env_register.o .libs/env_sig.o .libs/env_slice.o .libs/env_stat.o .libs/fileops_auto.o .libs/fop_basic.o .libs/fop_rec.o .libs/fop_util.o .libs/hash_func.o .libs/hmac.o .libs/log.o .libs/log_archive.o .libs/log_compare.o .libs/log_debug.o .libs/log_get.o .libs/log_method.o .libs/log_print.o .libs/log_put.o .libs/log_stat.o .libs/mkpath.o .libs/mp_alloc.o .libs/mp_backup.o .libs/mp_bh.o .libs/mp_fget.o .libs/mp_fmethod.o .libs/mp_fopen.o .libs/mp_fput.o .libs/mp_fset.o .libs/mp_method.o .libs/mp_mvcc.o .libs/mp_region.o .libs/mp_register.o .libs/mp_resize.o .libs/mp_stat.o .libs/mp_sync.o .libs/mp_trickle.o .libs/openflags.o .libs/os_abort.o .libs/os_abs.o .libs/os_alloc.o .libs/os_clock.o .libs/os_cpu.o .libs/os_ctime.o .libs/os_config.o .libs/os_dir.o .libs/os_errno.o .libs/os_fid.o .libs/os_flock.o .libs/os_fsync.o .libs/os_getenv.o .libs/os_handle.o .libs/os_map.o .libs/os_method.o .libs/os_mkdir.o .libs/os_open.o .libs/os_path.o .libs/os_pid.o .libs/os_rename.o .libs/os_rmdir.o .libs/os_root.o .libs/os_rpath.o .libs/os_rw.o .libs/os_seek.o .libs/os_stack.o .libs/os_stat.o .libs/os_tmpdir.o .libs/os_truncate.o .libs/os_uid.o .libs/os_unlink.o .libs/os_yield.o .libs/partition.o .libs/seq_stat.o .libs/sequence.o .libs/sha1.o .libs/snprintf.o .libs/txn.o .libs/txn_auto.o .libs/txn_chkpt.o .libs/txn_failchk.o .libs/txn_method.o .libs/txn_rec.o .libs/txn_recover.o .libs/txn_region.o .libs/txn_stat.o .libs/txn_util.o .libs/xa.o .libs/xa_map.o .libs/zerofill.o    -O3   -o .libs/libdb-6.2.dll -Wl,--enable-auto-image-base -Xlinker --out-implib -Xlinker .libs/libdb-6.2.dll.a
.libs/os_stat.o:os_stat.c:(.text+0x6c): undefined reference to `_tcsclen'
collect2.exe: error: ld returned 1 exit status
make: *** [libdb-6.2.la] Error 1
bash-3.1$
```

In that case, you need to tell R where to find BerkeleyDB STL. The [R Installation and Administration Manual, section Customizing Package Compilation](https://cran.r-project.org/doc/manuals/R-admin.html#Customizing-package-compilation) explains that you can do this by putting the following code in your ~/.R/Makevars file.

MacOS/clang++
```
CPPFLAGS=-I${HOME}/include
LDFLAGS=-L${HOME}/lib
```

Ubuntu/g++
```
CPPFLAGS=-I${HOME}/include
LDFLAGS=-L${HOME}/lib -Wl,-rpath=${HOME}/lib
```

## Successful installation

After you install BDB STL, you should see the following when you install PeakSegDisk.

MacOS/clang++
```
* installing to library '/Library/Frameworks/R.framework/Versions/3.2/Resources/library'
* installing *source* package 'PeakSegDisk' ...
** libs
clang++ -std=c++11 -I/Library/Frameworks/R.framework/Resources/include -DNDEBUG  -I/Users/wireless/include    -fPIC  -Wall -mtune=core2 -g -O2 -c PeakSegFPOPLog.cpp -o PeakSegFPOPLog.o
clang++ -std=c++11 -I/Library/Frameworks/R.framework/Resources/include -DNDEBUG  -I/Users/wireless/include    -fPIC  -Wall -mtune=core2 -g -O2 -c funPieceListLog.cpp -o funPieceListLog.o
clang++ -std=c++11 -I/Library/Frameworks/R.framework/Resources/include -DNDEBUG  -I/Users/wireless/include    -fPIC  -Wall -mtune=core2 -g -O2 -c interface.cpp -o interface.o
clang++ -std=c++11 -dynamiclib -Wl,-headerpad_max_install_names -undefined dynamic_lookup -single_module -multiply_defined suppress -L/Library/Frameworks/R.framework/Resources/lib -L/Users/wireless/lib -o PeakSegDisk.so PeakSegFPOPLog.o funPieceListLog.o interface.o -ldb_stl -F/Library/Frameworks/R.framework/.. -framework R -Wl,-framework -Wl,CoreFoundation
installing to /Library/Frameworks/R.framework/Versions/3.2/Resources/library/PeakSegDisk/libs
** R
** preparing package for lazy loading
** help
*** installing help indices
** building package indices
** testing if installed package can be loaded
* DONE (PeakSegDisk)
```

Ubuntu/g++
```
* installing to library ‘/gs/home/thocking/lib64/R/library’
* installing *source* package ‘PeakSegDisk’ ...
** libs
g++ -std=c++0x -I/home/thocking/lib64/R/include -DNDEBUG  "-I/home/thocking/include"    -fpic  -g -O2 -c PeakSegFPOPLog.cpp -o PeakSegFPOPLog.o
g++ -std=c++0x -I/home/thocking/lib64/R/include -DNDEBUG  "-I/home/thocking/include"    -fpic  -g -O2 -c funPieceListLog.cpp -o funPieceListLog.o
g++ -std=c++0x -I/home/thocking/lib64/R/include -DNDEBUG  "-I/home/thocking/include"    -fpic  -g -O2 -c interface.cpp -o interface.o
g++ -std=c++0x -shared -L/home/thocking/lib -Wl,-rpath=/home/thocking/lib -o PeakSegDisk.so PeakSegFPOPLog.o funPieceListLog.o interface.o -ldb_stl
installing to /gs/home/thocking/lib64/R/library/PeakSegDisk/libs
** R
** preparing package for lazy loading
** help
*** installing help indices
** building package indices
** testing if installed package can be loaded
* DONE (PeakSegDisk)
```

