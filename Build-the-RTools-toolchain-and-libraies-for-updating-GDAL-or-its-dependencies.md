Copied and condensed from https://github.com/firelab/gdalraster/issues/858, which was for adding `muparser` in RTools and enabling in GDAL. These are notes useful for building the cross-compiler tool chain in Linux, and testing changes under a Windows 11 virtual machine.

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


### Building the toolchain and libraries from source

Attempt to build the cross-compiler tool chain and bundled libraries on Linux, and then move them to a Windows machine and test.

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

_Test environment_

Windows 11 VM using `LXD` on Ubuntu 24.04, R 4.5.2, RTools45 installed with admin access (mainly, no user-level restrictions/group policy settings/desktop management etc. as noted in the Attempt 1 caveat):
* LXD Win11 set-up tutorial from Canonical: https://ubuntu.com/tutorials/how-to-install-a-windows-11-vm-using-lxd#1-overview
* LXD ref: https://documentation.ubuntu.com/lxd/latest/
* helpful tips, esp. "If your Win11 VM has no internet access, it may be necessary to adjust the Firewall rules of the LXD bridge network.": https://christaylordeveloper.co.uk/articles/run-win11-in-lxd-lxc-virtual-machine/

A second build was done with `muparser` enabled:
* `-DGDAL_USE_MUPARSER:BOOL=ON` added in `.../toolchain_libs/mxe/src/gdal.mk`
* `muparser` added in `settings.mk` to the `LOCAL_PKG_LIST`

(Edit: we probably should also add `muparser` to `$(PKG)_DEPS` in `gdal.mk`, but also appears to work without it.)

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

### Building the toolchain and libraries from source, with a branch-specific GDAL development version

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
