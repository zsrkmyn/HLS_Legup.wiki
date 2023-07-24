How to build on debian bullseye:

Failed on dragonegg, and later builds haven't been tested yet.

1. clone a llvm/ repo;
2. checkout to f60022375490;
3. copy all *.inc and *.def from llvm/repo to legup-4.0/llvm; and also copy llvm/utils/llvm-build/llvmbuild/main.py, and also a missing LLVMBuild.txt.
4. checkout llvm to 9f4f5d94cd9a；
5. copy all *.inc and *.def from llvm/repo to legup-4.0/llvm-2.9_mips;
6. install `libmariadb-dev-compat libtool-bin libmariadb-dev liblpsolve55-dev libisl-dev libgmp-dev autoconf tcl8.6-dev`;
7. apply the patch.diff;
8. cd legup-4.0/llvm && ./autoconf/AutoRegen.sh;
9. cd legup-4.0/llvm-2.9_mips && ./autoconf/AutoRegen.sh
10. Append --enable-targets=mips to llvm-2.9_mips configure line in legup-4.0/Makefile;
11. Add `#define USE_INTERP_ERRORLINE` and `#define USE_INTERP_RESULT` before including tcl.h in llvm/lib/Target/Verilog/LegupTcl.h;
12. cd legup-4.0 && PYTHON=/usr/bin/python2.7 make

For dragonegg, it requires gcc-4.8.

patch.diff

```diff
diff --git a/legup-4.0/llvm-2.9_mips/autoconf/AutoRegen.sh b/legup-4.0/llvm-2.9_mips/autoconf/AutoRegen.sh
index e6c46fdd..12e8e36f 100755
--- a/legup-4.0/llvm-2.9_mips/autoconf/AutoRegen.sh
+++ b/legup-4.0/llvm-2.9_mips/autoconf/AutoRegen.sh
@@ -14,10 +14,10 @@ clean() {
 ### Periods should be escaped with backslash for use by grep.
 ###
 ### If you update these, please also update docs/GettingStarted.html
-want_autoconf_version='2\.63'
+want_autoconf_version='2\.69'
 want_autoheader_version=$want_autoconf_version
-want_aclocal_version='1\.10\.1'
-want_libtool_version='2\.2\.6'
+want_aclocal_version='1\.16'
+want_libtool_version='2\.4\.6'
 ### END NOTE #########################################################
 
 outfile=configure
diff --git a/legup-4.0/llvm-2.9_mips/autoconf/configure.ac b/legup-4.0/llvm-2.9_mips/autoconf/configure.ac
index 3f05642e..ac1943ac 100644
--- a/legup-4.0/llvm-2.9_mips/autoconf/configure.ac
+++ b/legup-4.0/llvm-2.9_mips/autoconf/configure.ac
@@ -1344,7 +1344,7 @@ AC_DEFINE_UNQUOTED([USE_OPROFILE],$USE_OPROFILE,
 ##########
 # Figure out what C libraries are required to compile Tcl programs.
 #
-AC_SEARCH_LIBS(Tcl_Init, tcl8.5 tcl8.4 tcl8.3 tcl84 tcl83 tcl,,,)
+AC_SEARCH_LIBS(Tcl_Init, tcl8.6 tcl8.5 tcl8.4 tcl8.3 tcl84 tcl83 tcl,,,)
 
 ##########
 # Figure out where to get the TCL header files.
@@ -1352,7 +1352,7 @@ AC_SEARCH_LIBS(Tcl_Init, tcl8.5 tcl8.4 tcl8.3 tcl84 tcl83 tcl,,,)
 found=no
 AC_CHECK_HEADER(tcl.h, [found=yes])
 if test "$found" = "no"; then
-  for dir in /usr/include/tcl8.5 /usr/include/tcl8.4 /usr/include/tcl8.3 \
+  for dir in /usr/include/tcl8.6 /usr/include/tcl8.5 /usr/include/tcl8.4 /usr/include/tcl8.3 \
       /usr/local/include /usr/X11/include /usr/X11R6/include /usr/pkg/include \
       /usr/contrib/include /usr/include; do
     AC_CHECK_HEADER($dir/tcl.h, found=yes)
@@ -1452,7 +1452,7 @@ LDFLAGS=$new_ldflags
 found=no
 AC_CHECK_HEADER(mysql.h, [found=yes])
 if test "$found" = "no"; then
-for dir in /usr/include/mysql/ /usr/local/include /usr/contrib/include /usr/include; do
+for dir in /usr/include/mariadb/ /usr/include/mysql/ /usr/local/include /usr/contrib/include /usr/include; do
   AC_CHECK_HEADER($dir/mysql.h, found=yes)
   if test "$found" = "yes"; then
     LIBS="$LIBS -I$dir -lmysqlclient -lz"
diff --git a/legup-4.0/llvm/autoconf/AutoRegen.sh b/legup-4.0/llvm/autoconf/AutoRegen.sh
index e9b752ac..63024acf 100755
--- a/legup-4.0/llvm/autoconf/AutoRegen.sh
+++ b/legup-4.0/llvm/autoconf/AutoRegen.sh
@@ -16,7 +16,7 @@ clean() {
 ### If you update these, please also update docs/GettingStarted.rst
 want_autoconf_version='2\.69'
 want_autoheader_version=$want_autoconf_version
-want_aclocal_version='1\.14\.1'
+want_aclocal_version='1\.16'
 ### END NOTE #########################################################
 
 outfile=configure
diff --git a/legup-4.0/llvm/autoconf/configure.ac b/legup-4.0/llvm/autoconf/configure.ac
index b2c6b977..d7540c81 100644
--- a/legup-4.0/llvm/autoconf/configure.ac
+++ b/legup-4.0/llvm/autoconf/configure.ac
@@ -1592,7 +1592,7 @@ AC_SUBST(LIBXML2_INC)
 ##########
 # Figure out what C libraries are required to compile Tcl programs.
 #
-AC_SEARCH_LIBS(Tcl_Init, tcl8.5 tcl8.4 tcl8.3 tcl84 tcl83 tcl,,,)
+AC_SEARCH_LIBS(Tcl_Init, tcl8.6 tcl8.5 tcl8.4 tcl8.3 tcl84 tcl83 tcl,,,)
 
 ##########
 # Figure out where to get the TCL header files.
@@ -1600,7 +1600,7 @@ AC_SEARCH_LIBS(Tcl_Init, tcl8.5 tcl8.4 tcl8.3 tcl84 tcl83 tcl,,,)
 found=no
 AC_CHECK_HEADER(tcl.h, [found=yes])
 if test "$found" = "no"; then
-  for dir in /usr/include/tcl8.5 /usr/include/tcl8.4 /usr/include/tcl8.3 \
+  for dir in /usr/include/tcl8.6 /usr/include/tcl8.5 /usr/include/tcl8.4 /usr/include/tcl8.3 \
       /usr/local/include /usr/X11/include /usr/X11R6/include /usr/pkg/include \
       /usr/contrib/include /usr/include; do
     AC_CHECK_HEADER($dir/tcl.h, found=yes)
@@ -1749,7 +1749,7 @@ AC_SUBST(TARGET_LPSOLVE_INC)
 found=no
 AC_CHECK_HEADER(mysql.h, [found=yes])
 if test "$found" = "no"; then
-for dir in /usr/include/mysql/ /usr/local/include /usr/contrib/include /usr/include; do
+for dir in /usr/include/mariadb/ /usr/include/mysql/ /usr/local/include /usr/contrib/include /usr/include; do
   AC_CHECK_HEADER($dir/mysql.h, found=yes)
   if test "$found" = "yes"; then
     LIBS="$LIBS -I$dir -lmysqlclient -lz"
```