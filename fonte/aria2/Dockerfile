# aria2c.exe (Windows 64 bits, estático) a partir do código oficial 1.37.0, com o teto de
# conexões por servidor elevado de 16 para 64 (conexoes-64.patch). Baseado no Dockerfile.mingw oficial.
# Uso: tools\aria2\compilar.ps1
FROM ubuntu:22.04

ARG HOST=x86_64-w64-mingw32
ARG ARIA2_TAG=release-1.37.0

RUN apt-get update && \
    DEBIAN_FRONTEND="noninteractive" \
    apt-get install -y --no-install-recommends \
        make binutils autoconf automake autotools-dev libtool \
        patch ca-certificates \
        pkg-config git curl dpkg-dev gcc-mingw-w64 g++-mingw-w64 \
        autopoint libcppunit-dev libxml2-dev libgcrypt20-dev lzip

# Mesmas versões de dependências do Dockerfile.mingw oficial da 1.37.0 (zlib e c-ares pelo GitHub,
# porque os sites oficiais só mantêm a versão mais nova).
RUN curl -fL -O https://gmplib.org/download/gmp/gmp-6.3.0.tar.xz && \
    curl -fL -O https://github.com/libexpat/libexpat/releases/download/R_2_5_0/expat-2.5.0.tar.bz2 && \
    curl -fL -O https://www.sqlite.org/2023/sqlite-autoconf-3430100.tar.gz && \
    curl -fL -O https://github.com/madler/zlib/releases/download/v1.3/zlib-1.3.tar.gz && \
    curl -fL -O https://github.com/c-ares/c-ares/releases/download/cares-1_19_1/c-ares-1.19.1.tar.gz && \
    curl -fL -O https://libssh2.org/download/libssh2-1.11.0.tar.bz2

RUN tar xf gmp-6.3.0.tar.xz && cd gmp-6.3.0 && \
    ./configure --disable-shared --enable-static --prefix=/usr/local/$HOST --host=$HOST \
        --disable-cxx --enable-fat CFLAGS="-mtune=generic -O2 -g0" && \
    make -j$(nproc) install

RUN tar xf expat-2.5.0.tar.bz2 && cd expat-2.5.0 && \
    ./configure --disable-shared --enable-static --prefix=/usr/local/$HOST --host=$HOST \
        --build=`dpkg-architecture -qDEB_BUILD_GNU_TYPE` && \
    make -j$(nproc) install

RUN tar xf sqlite-autoconf-3430100.tar.gz && cd sqlite-autoconf-3430100 && \
    ./configure --disable-shared --enable-static --prefix=/usr/local/$HOST --host=$HOST \
        --build=`dpkg-architecture -qDEB_BUILD_GNU_TYPE` && \
    make -j$(nproc) install

RUN tar xf zlib-1.3.tar.gz && cd zlib-1.3 && \
    CC=$HOST-gcc AR=$HOST-ar LD=$HOST-ld RANLIB=$HOST-ranlib STRIP=$HOST-strip \
    ./configure --prefix=/usr/local/$HOST --libdir=/usr/local/$HOST/lib \
        --includedir=/usr/local/$HOST/include --static && \
    make -j$(nproc) install

RUN tar xf c-ares-1.19.1.tar.gz && cd c-ares-1.19.1 && \
    ./configure --disable-shared --enable-static --without-random --prefix=/usr/local/$HOST --host=$HOST \
        --build=`dpkg-architecture -qDEB_BUILD_GNU_TYPE` LIBS="-lws2_32" && \
    make -j$(nproc) install

RUN tar xf libssh2-1.11.0.tar.bz2 && cd libssh2-1.11.0 && \
    ./configure --disable-shared --enable-static --prefix=/usr/local/$HOST --host=$HOST \
        --build=`dpkg-architecture -qDEB_BUILD_GNU_TYPE` LIBS="-lws2_32" && \
    make -j$(nproc) install

COPY conexoes-64.patch /conexoes-64.patch
RUN git clone -b $ARIA2_TAG --depth 1 https://github.com/aria2/aria2 && \
    cd aria2 && patch -p1 < /conexoes-64.patch && \
    grep -q '1, 64, .x.' src/OptionHandlerFactory.cc && \
    autoreconf -i && HOST=$HOST ./mingw-config && make -j$(nproc) && \
    $HOST-strip src/aria2c.exe
