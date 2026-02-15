Copied from https://github.com/firelab/gdalraster/issues/858, which was for adding `muparser` in RTools and enabling in GDAL. These are notes useful for building the cross-compiler tool chain in Linux, and testing changes under a Windows 11 virtual machine. Copied selected notes from that issue, otherwise unedited for now.

## Build the RTools toolchain and libraies for updating GDAL or its dependencies

The RTools toolchain and bundled libraries are built using a modified version of [MXE](https://mxe.cc/), which is available [here](https://svn.r-project.org/R-dev-web/trunk/WindowsBuilds/winutf8/ucrt3/toolchain_libs/mxe).

The RTools MXE build [recipe for GDAL](https://svn.r-project.org/R-dev-web/trunk/WindowsBuilds/winutf8/ucrt3/toolchain_libs/mxe/src/gdal.mk) sets `-DGDAL_USE_EXTERNAL_LIBS:BOOL=OFF`:
>Explicitly enable packages known to work to avoid CMake auto-detection enabling a package that might not work

Section _Adding/updating an MXE package_ in [Howto: Building R-devel and packages on Windows](https://cran.r-project.org/bin/windows/base/howto-R-devel.html) (Tomas Kalibera):

>First, many packages are already available in MXE; if they just work, they only need to be added to `settings.mk`.

>If your package needs a library not currently supported by the modified version of MXE used to build in this toolchain, you are welcome to provide a build configuration for such library. Primarily, such package configuration would be contributed directly to upstream MXE, which may be a forcing function to test such package in a wider context (e.g. also dynamic linking, also MSVCRT, etc), but a much wider group of users will be able to benefit from that. Also, it would reduce the maintenance overhead of Rtools.

Section _Building the toolchain and libraries from source_

>The toolchain and libraries are built using a modified version of MXE, which is available [here](https://svn.r-project.org/R-dev-web/trunk/WindowsBuilds/winutf8/ucrt3/toolchain_libs/mxe). The build is run on an x86_64 Linux machine, so it involves building a GCC14/MinGW-w64/UCRT cross-compilation toolchain, cross-compiling a large number of libraries needed by R and R packages, and then building also a native compiler toolchain so that R and R packages can be built natively on Windows.

>Scripts for setting up the build in docker running Ubuntu, Debian or Fedora are available [here](https://svn.r-project.org/R-dev-web/trunk/WindowsBuilds/winutf8/ucrt3/toolchain_libs/). However, this is easy enough and convenient to run natively. On Ubuntu 24.04, following the [MXE documentation](https://mxe.cc/#requirements-debian), install these packages...


### Attempt 1 Building the toolchain and libraries from source (fails)

Attempt to build the cross-compiler tool chain and bundled libraries on Linux, and then move them to a Windows machine and test.

_Important caveat_: Currently the only Windows machine I have access to is a work laptop, without admin access, running automated desktop management that may interfere with these processes.

Start with a working RTools 4.5, revision 6691, that successfully builds R packages including gdalraster on Windows.

On Ubuntu 24.04, build the toolchain and libraries in Docker (this takes a while, but see the section "Setting up MXE build from pre-built tarballs" in https://cran.r-project.org/bin/windows/base/howto-R-devel.html for speeding up repeated compilations):

```bash
svn checkout -r 6691 https://svn.r-project.org/R-dev-web/trunk/WindowsBuilds/winutf8/ucrt3/toolchain_libs
cd toolchain_libs/
chmod +x build.sh
chmod +x build_in_docker.sh
./build_in_docker.sh
```

The build appears to complete successfully and expected output is in the created directory `build`, including file `gcc14_ucrt3_full.tar.zst`. From that file, the directory `x86_64-w64-mingw32.static.posix` is copied to the Windows machine, over the existing directory in the RTools installation, as described in section _Adding/updating an MXE package_ in [Howto: Building R-devel and packages on Windows](https://cran.r-project.org/bin/windows/base/howto-R-devel.html).

Attempt to install gdalraster in R fails without much detail in the error messages:

<details>
<summary>Output</summary>

```
── R CMD build ─────────────────────────────────────────────────────────────────────────────────────────────────────────
   checking for file 'C:\Users\christoney\AppData\Local\Temp\RtmpYLg45I\remotesb1017772218\firelab-gdalraster-d594e8c/DE✔  checking for file 'C:\Users\christoney\AppData\Local\Temp\RtmpYLg45I\remotesb1017772218\firelab-gdalraster-d594e8c/DESCRIPTION' (585ms)
─  preparing 'gdalraster': (5.6s)
✔  checking DESCRIPTION meta-information ...
─  cleaning src
─  checking for LF line-endings in source and make files and shell scripts (2.8s)
─  checking for empty or unneeded directories
─  building 'gdalraster_2.4.0.tar.gz' (3.8s)
   Warning: file 'gdalraster/cleanup' did not have execute permissions: corrected
   Warning: file 'gdalraster/configure' did not have execute permissions: corrected

* installing *source* package 'gdalraster' ...
** this is package 'gdalraster' version '2.4.0'
** using staged installation

   **********************************************
   WARNING: this package has a configure script
         It probably needs manual configuration
   **********************************************


** libs
rm -f gdalraster.dll RcppExports.o cmb_table.o gdal_dt.o gdal_exp.o gdal_mdim.o gdal_vsi.o gdalalg.o gdalraster.o gdalvector.o geom_api.o ogr_util.o progress_r.o rcpp_util.o running_stats.o srs_api.o transform.o vsifile.o
cp -r "D:/rtools45/x86_64-w64-mingw32.static.posix/share/gdal" ../inst/
cp -r "D:/rtools45/x86_64-w64-mingw32.static.posix/share/proj" ../inst/
g++  -std=gnu++17 -I"C:/R/R-45~1.0/include" -DNDEBUG  -I'C:/R/R-4.5.0/library/nanoarrow/include' -I'C:/R/R-4.5.0/library/Rcpp/include' -I'C:/R/R-4.5.0/library/RcppInt64/include'   -I"D:/rtools45/x86_64-w64-mingw32.static.posix/include"      -O2 -Wall  -mfpmath=sse -msse2 -mstackrealign    -c RcppExports.cpp -o RcppExports.o
g++  -std=gnu++17 -I"C:/R/R-45~1.0/include" -DNDEBUG  -I'C:/R/R-4.5.0/library/nanoarrow/include' -I'C:/R/R-4.5.0/library/Rcpp/include' -I'C:/R/R-4.5.0/library/RcppInt64/include'   -I"D:/rtools45/x86_64-w64-mingw32.static.posix/include"      -O2 -Wall  -mfpmath=sse -msse2 -mstackrealign    -c cmb_table.cpp -o cmb_table.o
g++  -std=gnu++17 -I"C:/R/R-45~1.0/include" -DNDEBUG  -I'C:/R/R-4.5.0/library/nanoarrow/include' -I'C:/R/R-4.5.0/library/Rcpp/include' -I'C:/R/R-4.5.0/library/RcppInt64/include'   -I"D:/rtools45/x86_64-w64-mingw32.static.posix/include"      -O2 -Wall  -mfpmath=sse -msse2 -mstackrealign    -c gdal_dt.cpp -o gdal_dt.o
g++  -std=gnu++17 -I"C:/R/R-45~1.0/include" -DNDEBUG  -I'C:/R/R-4.5.0/library/nanoarrow/include' -I'C:/R/R-4.5.0/library/Rcpp/include' -I'C:/R/R-4.5.0/library/RcppInt64/include'   -I"D:/rtools45/x86_64-w64-mingw32.static.posix/include"      -O2 -Wall  -mfpmath=sse -msse2 -mstackrealign    -c gdal_exp.cpp -o gdal_exp.o
g++  -std=gnu++17 -I"C:/R/R-45~1.0/include" -DNDEBUG  -I'C:/R/R-4.5.0/library/nanoarrow/include' -I'C:/R/R-4.5.0/library/Rcpp/include' -I'C:/R/R-4.5.0/library/RcppInt64/include'   -I"D:/rtools45/x86_64-w64-mingw32.static.posix/include"      -O2 -Wall  -mfpmath=sse -msse2 -mstackrealign    -c gdal_mdim.cpp -o gdal_mdim.o
g++  -std=gnu++17 -I"C:/R/R-45~1.0/include" -DNDEBUG  -I'C:/R/R-4.5.0/library/nanoarrow/include' -I'C:/R/R-4.5.0/library/Rcpp/include' -I'C:/R/R-4.5.0/library/RcppInt64/include'   -I"D:/rtools45/x86_64-w64-mingw32.static.posix/include"      -O2 -Wall  -mfpmath=sse -msse2 -mstackrealign    -c gdal_vsi.cpp -o gdal_vsi.o
g++  -std=gnu++17 -I"C:/R/R-45~1.0/include" -DNDEBUG  -I'C:/R/R-4.5.0/library/nanoarrow/include' -I'C:/R/R-4.5.0/library/Rcpp/include' -I'C:/R/R-4.5.0/library/RcppInt64/include'   -I"D:/rtools45/x86_64-w64-mingw32.static.posix/include"      -O2 -Wall  -mfpmath=sse -msse2 -mstackrealign    -c gdalalg.cpp -o gdalalg.o
g++  -std=gnu++17 -I"C:/R/R-45~1.0/include" -DNDEBUG  -I'C:/R/R-4.5.0/library/nanoarrow/include' -I'C:/R/R-4.5.0/library/Rcpp/include' -I'C:/R/R-4.5.0/library/RcppInt64/include'   -I"D:/rtools45/x86_64-w64-mingw32.static.posix/include"      -O2 -Wall  -mfpmath=sse -msse2 -mstackrealign    -c gdalraster.cpp -o gdalraster.o
g++  -std=gnu++17 -I"C:/R/R-45~1.0/include" -DNDEBUG  -I'C:/R/R-4.5.0/library/nanoarrow/include' -I'C:/R/R-4.5.0/library/Rcpp/include' -I'C:/R/R-4.5.0/library/RcppInt64/include'   -I"D:/rtools45/x86_64-w64-mingw32.static.posix/include"      -O2 -Wall  -mfpmath=sse -msse2 -mstackrealign    -c gdalvector.cpp -o gdalvector.o
g++  -std=gnu++17 -I"C:/R/R-45~1.0/include" -DNDEBUG  -I'C:/R/R-4.5.0/library/nanoarrow/include' -I'C:/R/R-4.5.0/library/Rcpp/include' -I'C:/R/R-4.5.0/library/RcppInt64/include'   -I"D:/rtools45/x86_64-w64-mingw32.static.posix/include"      -O2 -Wall  -mfpmath=sse -msse2 -mstackrealign    -c geom_api.cpp -o geom_api.o
g++  -std=gnu++17 -I"C:/R/R-45~1.0/include" -DNDEBUG  -I'C:/R/R-4.5.0/library/nanoarrow/include' -I'C:/R/R-4.5.0/library/Rcpp/include' -I'C:/R/R-4.5.0/library/RcppInt64/include'   -I"D:/rtools45/x86_64-w64-mingw32.static.posix/include"      -O2 -Wall  -mfpmath=sse -msse2 -mstackrealign    -c ogr_util.cpp -o ogr_util.o
g++  -std=gnu++17 -I"C:/R/R-45~1.0/include" -DNDEBUG  -I'C:/R/R-4.5.0/library/nanoarrow/include' -I'C:/R/R-4.5.0/library/Rcpp/include' -I'C:/R/R-4.5.0/library/RcppInt64/include'   -I"D:/rtools45/x86_64-w64-mingw32.static.posix/include"      -O2 -Wall  -mfpmath=sse -msse2 -mstackrealign    -c progress_r.cpp -o progress_r.o
g++  -std=gnu++17 -I"C:/R/R-45~1.0/include" -DNDEBUG  -I'C:/R/R-4.5.0/library/nanoarrow/include' -I'C:/R/R-4.5.0/library/Rcpp/include' -I'C:/R/R-4.5.0/library/RcppInt64/include'   -I"D:/rtools45/x86_64-w64-mingw32.static.posix/include"      -O2 -Wall  -mfpmath=sse -msse2 -mstackrealign    -c rcpp_util.cpp -o rcpp_util.o
g++  -std=gnu++17 -I"C:/R/R-45~1.0/include" -DNDEBUG  -I'C:/R/R-4.5.0/library/nanoarrow/include' -I'C:/R/R-4.5.0/library/Rcpp/include' -I'C:/R/R-4.5.0/library/RcppInt64/include'   -I"D:/rtools45/x86_64-w64-mingw32.static.posix/include"      -O2 -Wall  -mfpmath=sse -msse2 -mstackrealign    -c running_stats.cpp -o running_stats.o
g++  -std=gnu++17 -I"C:/R/R-45~1.0/include" -DNDEBUG  -I'C:/R/R-4.5.0/library/nanoarrow/include' -I'C:/R/R-4.5.0/library/Rcpp/include' -I'C:/R/R-4.5.0/library/RcppInt64/include'   -I"D:/rtools45/x86_64-w64-mingw32.static.posix/include"      -O2 -Wall  -mfpmath=sse -msse2 -mstackrealign    -c srs_api.cpp -o srs_api.o
g++  -std=gnu++17 -I"C:/R/R-45~1.0/include" -DNDEBUG  -I'C:/R/R-4.5.0/library/nanoarrow/include' -I'C:/R/R-4.5.0/library/Rcpp/include' -I'C:/R/R-4.5.0/library/RcppInt64/include'   -I"D:/rtools45/x86_64-w64-mingw32.static.posix/include"      -O2 -Wall  -mfpmath=sse -msse2 -mstackrealign    -c transform.cpp -o transform.o
g++  -std=gnu++17 -I"C:/R/R-45~1.0/include" -DNDEBUG  -I'C:/R/R-4.5.0/library/nanoarrow/include' -I'C:/R/R-4.5.0/library/Rcpp/include' -I'C:/R/R-4.5.0/library/RcppInt64/include'   -I"D:/rtools45/x86_64-w64-mingw32.static.posix/include"      -O2 -Wall  -mfpmath=sse -msse2 -mstackrealign    -c vsifile.cpp -o vsifile.o
D:\rtools45\x86_64-w64-mingw32.static.posix\bin\nm.exe: 'RcppExports.o': No such file
D:\rtools45\x86_64-w64-mingw32.static.posix\bin\nm.exe: 'cmb_table.o': No such file
D:\rtools45\x86_64-w64-mingw32.static.posix\bin\nm.exe: 'gdal_dt.o': No such file
D:\rtools45\x86_64-w64-mingw32.static.posix\bin\nm.exe: 'gdal_exp.o': No such file
D:\rtools45\x86_64-w64-mingw32.static.posix\bin\nm.exe: 'gdal_mdim.o': No such file
D:\rtools45\x86_64-w64-mingw32.static.posix\bin\nm.exe: 'gdal_vsi.o': No such file
D:\rtools45\x86_64-w64-mingw32.static.posix\bin\nm.exe: 'gdalalg.o': No such file
D:\rtools45\x86_64-w64-mingw32.static.posix\bin\nm.exe: 'gdalraster.o': No such file
D:\rtools45\x86_64-w64-mingw32.static.posix\bin\nm.exe: 'gdalvector.o': No such file
D:\rtools45\x86_64-w64-mingw32.static.posix\bin\nm.exe: 'geom_api.o': No such file
D:\rtools45\x86_64-w64-mingw32.static.posix\bin\nm.exe: 'ogr_util.o': No such file
D:\rtools45\x86_64-w64-mingw32.static.posix\bin\nm.exe: 'progress_r.o': No such file
D:\rtools45\x86_64-w64-mingw32.static.posix\bin\nm.exe: 'rcpp_util.o': No such file
D:\rtools45\x86_64-w64-mingw32.static.posix\bin\nm.exe: 'running_stats.o': No such file
D:\rtools45\x86_64-w64-mingw32.static.posix\bin\nm.exe: 'srs_api.o': No such file
D:\rtools45\x86_64-w64-mingw32.static.posix\bin\nm.exe: 'transform.o': No such file
D:\rtools45\x86_64-w64-mingw32.static.posix\bin\nm.exe: 'vsifile.o': No such file
g++ -shared -s -static-libgcc -o gdalraster.dll tmp.def RcppExports.o cmb_table.o gdal_dt.o gdal_exp.o gdal_mdim.o gdal_vsi.o gdalalg.o gdalraster.o gdalvector.o geom_api.o ogr_util.o progress_r.o rcpp_util.o running_stats.o srs_api.o transform.o vsifile.o -LD:/rtools45/x86_64-w64-mingw32.static.posix/lib -lgdal -larmadillo -lopenblas -lgomp -lmingwthrd -lgfortran -lquadmath -lgeotiff -lpoppler -lharfbuzz -lfreetype -lharfbuzz_too -lfreetype_too -lglib-2.0 -lintl -latomic -lwinmm -lshlwapi -luuid -lpng -lgif -lnetcdf -lhdf5_hl -lblosc -llz4 -lgta -lmfhdf -lportablexdr -ldf -lkea -lhdf5_cpp -lhdf5 -lwsock32 -lsz -lopenjp2 -llcms2 -lpng16 -lpcre2-8 -lspatialite -ladvapi32 -lbrotlidec -lbrotlicommon -lssh2 -lgcrypt -lgpg-error -lnghttp2 -lpsl -lidn2 -lunistring -lcharset -ldl -lmysqlclient -lpq -lpgcommon -lpgport -lpthread -lwldap32 -lsecur32 -lodbc32 -lodbccp32 -lfreexl -liconv -lminizip -lbz2 -lbcrypt -lssl -lcrypto -lws2_32 -lgdi32 -lcrypt32 -lexpat -lxml2 -lgeos_c -lgeos -lpsapi -lproj -lshell32 -lole32 -lsqlite3 -ltiff -lwebp -lsharpyuv -lm -lzstd -llzma -ljpeg -ldeflate -lz -lcurl -ljson-c -lstdc++ -LD:/rtools45/x86_64-w64-mingw32.static.posix/lib -lcurl -lsecur32 -lnghttp2 -lidn2 -lunistring -liconv -lcharset -lwldap32 -lssh2 -lssh2 -lgcrypt -lgpg-error -lws2_32 -lz -lgcrypt -lgpg-error -lws2_32 -lgcrypt -lgpg-error -lws2_32 -lgcrypt -lgpg-error -lws2_32 -lz -lpsl -lunistring -lws2_32 -lidn2 -lunistring -liconv -lcharset -lbcrypt -ladvapi32 -lcrypt32 -lssl -lcrypto -lssl -lz -lws2_32 -lgdi32 -lcrypt32 -lcrypto -lz -lws2_32 -lgdi32 -lcrypt32 -lgdi32 -lzstd -lbrotlidec -lbrotlidec -lbrotlicommon -lbrotlicommon -lz -lpsl -lunistring -lws2_32 -lidn2 -lunistring -liconv -lcharset -lbrotlidec -lbrotlicommon -lpthread -LD:/rtools45/x86_64-w64-mingw32.static.posix -LD:/rtools45/x86_64-w64-mingw32.static.posix -lsecur32 -lidn2 -lunistring -liconv -lcharset -lwldap32 -lssh2 -lgcrypt -lgpg-error -lws2_32 -lz -lgcrypt -lgpg-error -lws2_32 -lgcrypt -lgpg-error -lws2_32 -lws2_32 -lz -lpsl -lunistring -lws2_32 -lidn2 -lunistring -liconv -lcharset -lbcrypt -ladvapi32 -lcrypt32 -lssl -lcrypto -lz -lws2_32 -lgdi32 -lcrypt32 -lcrypto -lz -lws2_32 -lgdi32 -lcrypt32 -lgdi32 -lbrotlidec -lbrotlidec -lbrotlicommon -lbrotlicommon -lunistring -lws2_32 -lidn2 -lunistring -liconv -lcharset -lbrotlicommon -lpthread -liconv -lcharset -lz -LD:/rtools45/x86_64-w64-mingw32.static.posix/lib -lbrotlicommon -LD:/rtools45/x86_64-w64-mingw32.static.posix -lz -lws2_32 -lgdi32 -lcrypt32 -lcrypto -lgdi32 -lcrypt32 -lunistring -lidn2 -lunistring -liconv -lcharset -lgcrypt -lgpg-error -lws2_32 -lz -LD:/rtools45/x86_64-w64-mingw32.static.posix/lib -lgcrypt -lgpg-error -lws2_32 -LD:/rtools45/x86_64-w64-mingw32.static.posix/lib -LD:/rtools45/x86_64-w64-mingw32.static.posix/lib -LD:/rtools45/x86_64-w64-mingw32.static.posix/lib -LD:/rtools45/x86_64-w64-mingw32.static.posix/lib -lgcrypt -lgpg-error -lws2_32 -LD:/rtools45/x86_64-w64-mingw32.static.posix/lib -lws2_32 -liconv -lcharset -lz -lbrotlidec -LD:/rtools45/x86_64-w64-mingw32.static.posix/lib -lbrotlicommon -lzstd -lssl -LD:/rtools45/x86_64-w64-mingw32.static.posix -lz -lws2_32 -lgdi32 -lcrypt32 -lcrypto -lgdi32 -lcrypt32 -lunistring -liconv -lcharset -lssh2 -lgcrypt -lgpg-error -lws2_32 -lz -LD:/rtools45/x86_64-w64-mingw32.static.posix/lib -lgcrypt -lgpg-error -lws2_32 -LD:/rtools45/x86_64-w64-mingw32.static.posix/lib -LD:/rtools45/x86_64-w64-mingw32.static.posix/lib -LD:/rtools45/x86_64-w64-mingw32.static.posix/lib -LD:/rtools45/x86_64-w64-mingw32.static.posix/lib -lgcrypt -lgpg-error -lws2_32 -LD:/rtools45/x86_64-w64-mingw32.static.posix/lib -lgcrypt -lgpg-error -lz -lnghttp2 -lpsl -lunistring -lws2_32 -lidn2 -lunistring -liconv -lcharset -lLerc -lstdc++ -LD:/rtools45/x86_64-w64-mingw32.static.posix/lib/x64 -LD:/rtools45/x86_64-w64-mingw32.static.posix/lib -LC:/R/R-45~1.0/bin/x64 -lR
no DLL was created
ERROR: compilation failed for package 'gdalraster'
* removing 'C:/R/R-4.5.0/library/gdalraster'
Warning message:
In i.p(...) :
  installation of package 'C:/Users/CHRIST~1/AppData/Local/Temp/RtmpYLg45I/fileb1067859fc/gdalraster_2.4.0.tar.gz' had non-zero exit status
```

</details>

### Attempt 2 Building the toolchain and libraries from source with `muparser` enabled (succeeds)

_Updated test environment_
Windows 11 VM using `LXD` on Ubuntu 24.04, R 4.5.2, RTools45 installed with admin access (mainly, no user-level restrictions/group policy settings/desktop management etc. as noted in the Attempt 1 caveat):
* LXD Win11 set-up tutorial from Canonical: https://ubuntu.com/tutorials/how-to-install-a-windows-11-vm-using-lxd#1-overview
* LXD ref: https://documentation.ubuntu.com/lxd/latest/
* helpful tips, esp. "If your Win11 VM has no internet access, it may be necessary to adjust the Firewall rules of the LXD bridge network.": https://christaylordeveloper.co.uk/articles/run-win11-in-lxd-lxc-virtual-machine/

Building the unmodified toolchain from source and testing on Windows, as described in Attempt 1 above, succeeds when tested under the Windows 11 VM.

A second build was done with `muparser` enabled:
* `-DGDAL_USE_MUPARSER:BOOL=ON` added in `.../toolchain_libs/mxe/src/gdal.mk`
* `muparser` added in `settings.mk` to the `LOCAL_PKG_LIST`

(Edit: we probably should also add `muparser` to `$(PKG)_DEPS` in `gdal.mk`, but that was not done for Attempt 2 and appears to work without it.)

`muparser` is now available as a VRT expression dialect in R Windows (previously gave `"none"`):
```r
# Windows 11 VM
# RTools45 rev 6691 modified to enable muparser
# this should work with gdalraster >= 2.3
# dev version 2.4.0.9010 installed from source
remotes::install_github("firelab/gdalraster")

library(gdalraster)
#> GDAL 3.11.4 (released 2025-09-04), GEOS 3.13.1, PROJ 9.7.0

gdal_get_driver_md("VRT", "ExpressionDialects")
#> [1] "muparser"
```

### Attempt 3: Building the toolchain and libraries from source, with a branch-specific GDAL development version

Not needed specifically for `muparser`, but adding this for documentation and potential future reference. In some cases we may want to build a modified GDAL, e.g., a development branch for an unmerged PR. The MXE build can use "branch tracking" as described in https://mxe.cc/#creating-packages.

Here we build against a GDAL 3.13 dev branch:
 * the patch in `toolchain_libs/mxe/src/gdal-3-new-poppler.patch` is no longer needed (file removed)
   * issue is fixed since GDAL 3.11.5 release
   * https://github.com/OSGeo/gdal/pull/13175
* set `$(PKG)_GH_CONF := owner/repo/branches/<branch name>` instead of the `$(PKG)_FILE`, `$(PKG)_SUBDIR`, `$(PKG)_URL` and `$(PKG)_UPDATE` sections in file `toolchain_libs/mxe/src/gdal.mk`
* set `$(PKG)_VERSION  := <latest commit on branch>`
* filled `$(PKG)_CHECKSUM` using: `make update-checksum-gdal`
* added build options `-DCMAKE_BUILD_TYPE='Release'` and ` -DBUILD_TESTING=OFF` so that the directory `autotest` will not be built

An example `toolchain_libs/mxe/src/gdal.mk`, modified to build from GDAL 3.13 dev branch for https://github.com/OSGeo/gdal/pull/13592:

<details>
<summary>Code</summary>

```
# This file is part of MXE. See LICENSE.md for licensing information.
# Modified for locally testing https://github.com/OSGeo/gdal/pull/13592

PKG             := gdal
$(PKG)_WEBSITE  := https://www.gdal.org/
$(PKG)_DESCR    := GDAL
$(PKG)_IGNORE   :=
# $(PKG)_VERSION  := 3.11.4
# $(PKG)_CHECKSUM := 6401eba2bb63f5ef7a08d2157f240194f06d508d096898a705637aeea9d3bbe8
# $(PKG)_SUBDIR   := gdal-$($(PKG)_VERSION)
# $(PKG)_FILE     := gdal-$($(PKG)_VERSION).tar.xz
# $(PKG)_URL      := https://download.osgeo.org/gdal/$($(PKG)_VERSION)/$($(PKG)_FILE)
$(PKG)_VERSION  := 86741aa
$(PKG)_CHECKSUM := 8b50c8078eeb97a5b3f8160f654928ec7fcd46e9ee40755646ebe627db43ac86
$(PKG)_GH_CONF  := rouault/gdal/branches/remove_GDAL_STATIC_REGISTER_ALG
$(PKG)_DEPS     := cc armadillo curl expat geos giflib gta hdf4 hdf5 \
                   jpeg json-c libdeflate lerc libgeotiff libmysqlclient libpng libxml2 \
                   muparser netcdf openjpeg postgresql proj spatialite sqlite tiff zlib \
                   poppler freetype kealib blosc

# define $(PKG)_UPDATE
#        $(WGET) -q -O- 'https://download.osgeo.org/gdal/CURRENT' | \
#        $(SED) -n 's,.*title="gdal-\([0-9.]*\)\.tar\.gz\.md5".*,\1,p'| \
#        tail -1
# endef

define $(PKG)_BUILD
    # Explicitly enable packages known to work to avoid CMake auto-detection
    # enabling a package that might not work
    cd '$(BUILD_DIR)' && $(TARGET)-cmake '$(SOURCE_DIR)' \
        -DCMAKE_CXX_FLAGS='-Wno-deprecated-copy -Wno-class-memaccess $(if $(BUILD_STATIC),-DOPJ_STATIC -DCURL_STATICLIB -DLERC_STATIC,)' \
        -DCMAKE_BUILD_TYPE='Release' \
        -DBUILD_TESTING=OFF \
        -DCMAKE_C_FLAGS='-Wno-format' \
        -DBUILD_PYTHON_BINDINGS=OFF \
        -DGDAL_USE_EXTERNAL_LIBS:BOOL=OFF \
        -DGDAL_USE_ARMADILLO:BOOL=ON \
        -DGDAL_USE_BISON:BOOL=ON \
        -DGDAL_USE_BLOSC:BOOL=ON \
        -DGDAL_USE_CURL:BOOL=ON \
        -DGDAL_USE_EXPAT:BOOL=ON \
        -DGDAL_USE_FREEXL:BOOL=ON \
        -DGDAL_USE_GEOS:BOOL=ON \
        -DGDAL_USE_GIF:BOOL=ON \
        -DGDAL_USE_GTA:BOOL=ON \
        -DGDAL_USE_GEOTIFF:BOOL=ON \
        -DGDAL_USE_TIFF:BOOL=ON \
        -DGDAL_USE_LERC:BOOL=ON \
        -DGDAL_USE_DEFLATE:BOOL=OFF \
        -DGDAL_USE_HDF4:BOOL=ON \
        -DGDAL_USE_HDF5:BOOL=ON \
        -DGDAL_USE_ICONV:BOOL=ON \
        -DGDAL_USE_JPEG:BOOL=ON \
        -DGDAL_USE_JSONC:BOOL=ON \
        -DGDAL_USE_JAVA:BOOL=ON \
        -DGDAL_USE_KEA:BOOL=ON \
        -DGDAL_USE_LZ4:BOOL=ON \
        -DGDAL_USE_LIBLZMA:BOOL=ON \
        -DGDAL_USE_LIBXML2:BOOL=ON \
        -DGDAL_USE_MUPARSER:BOOL=ON \
        -DGDAL_USE_MYSQL:BOOL=ON \
        -DGDAL_USE_NETCDF:BOOL=ON \
        -DGDAL_USE_ODBC:BOOL=ON \
        -DGDAL_USE_OPENJPEG:BOOL=ON \
        -DGDAL_USE_OPENSSL:BOOL=ON \
        -DGDAL_USE_PCRE2:BOOL=ON \
        -DGDAL_USE_PNG:BOOL=ON \
        -DGDAL_USE_PROJ:BOOL=ON \
        -DGDAL_USE_PERL:BOOL=ON \
        -DGDAL_USE_POPPLER:BOOL=ON \
        -DGDAL_USE_POSTGRESQL:BOOL=ON \
        -DGDAL_USE_SPATIALITE:BOOL=ON \
        -DSPATIALITE_INCLUDE_DIR=$(PREFIX)/$(TARGET)/include/ \
        -DFREEXL_INCLUDE_DIR=$(PREFIX)/$(TARGET)/include/ \
        -DGDAL_USE_SQLITE3:BOOL=ON \
        -DGDAL_USE_WEBP:BOOL=ON \
        -DGDAL_USE_ZLIB:BOOL=ON \
        -DGDAL_USE_ZSTD:BOOL=ON \
        -DBUILD_SHARED_LIBS:BOOL=$(if $(BUILD_SHARED),ON,OFF) \
        -DHDF5_USE_STATIC_LIBRARIES:BOOL=$(if $(BUILD_SHARED),OFF,ON) \
        -DBLA_STATIC=$(if $(BUILD_SHARED),OFF,ON) \
        -DBLA_VENDOR="OpenBLAS"

    # Known not to work or disabled in previous versions
    # -DGDAL_USE_THREADS:BOOL=ON \
    # -DGDAL_USE_OPENEXR:BOOL=ON \

    $(MAKE) VERBOSE=1 -C '$(BUILD_DIR)' -j '$(JOBS)'
    $(MAKE) VERBOSE=1 -C '$(BUILD_DIR)' -j '$(JOBS)' install/strip

    # fix pkg-config file
    echo 'Requires.private: libcurl lerc' \
        >> '$(PREFIX)/$(TARGET)/lib/pkgconfig/$(PKG).pc'
    $(SED) -i -e 's/-lshell32\.lib/-lshell32/g' \
        '$(PREFIX)/$(TARGET)/lib/pkgconfig/$(PKG).pc'
    $(SED) -i -e 's/-lole32\.lib/-lole32/g' \
        '$(PREFIX)/$(TARGET)/lib/pkgconfig/$(PKG).pc'

    # fix cmake file, avoid absolute paths to libraries
    $(SED) -i -e 's!\(/[^/;]\+\)\+/lib/lib\([[:alnum:]_-]\+\).a!\2!g' \
                 '$(PREFIX)/$(TARGET)/lib/cmake/$(PKG)/GDAL-targets.cmake'
    $(SED) -i -e 's-\(/[^/;]\+\)\+/libgomp.a-gomp-g' \
                 '$(PREFIX)/$(TARGET)/lib/cmake/$(PKG)/GDAL-targets.cmake'
    $(SED) -i -e 's-\(/[^/;]\+\)\+/libomp.dll.a-omp-g' \
                 '$(PREFIX)/$(TARGET)/lib/cmake/$(PKG)/GDAL-targets.cmake'

    ln -sf '$(PREFIX)/$(TARGET)/bin/gdal-config' '$(PREFIX)/bin/$(TARGET)-gdal-config'
endef
```

</details>

The RTools build libraries were updated on the Win 11 machine as in Examples 1 & 2 above (copied directory `x86_64-w64-mingw32.static.posix` from the Linux build host), and gdalraster was built against the updated GDAL:

```r
# Windows 11 VM
# RTools45 rev 6691 modified to enable muparser
# modified to use a GDAL 3.13 dev branch for https://github.com/OSGeo/gdal/pull/13592
# gdalraster version 2.4.0.9010 installed from source:
remotes::install_github("firelab/gdalraster")

library(gdalraster)
#> GDAL 3.13.0dev (released NA), GEOS 3.13.1, PROJ 9.7.0

gdal_get_driver_md("VRT", "ExpressionDialects")
#> [1] "muparser"
```

See also: https://github.com/firelab/gdalraster/issues/826#issuecomment-3695255217

### Poppler-related fixes in GDAL

* more recent, compatibility with Poppler 26.01.0 https://github.com/OSGeo/gdal/pull/13668
* more poppler fixes in gdal, leaving here for reference (Poppler 26.02.0) https://github.com/OSGeo/gdal/pull/13851
