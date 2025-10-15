pkgname=live-media
pkgver=2025.10.13
pkgrel=1
pkgdesc='Set of C++ libraries for multimedia streaming'
url='http://live555.com/liveMedia'
arch=('x86_64')
license=('LGPL-3.0-or-later')
depends=(
    'gcc-libs'
    'openssl'
)
source=(http://live555.com/liveMedia/public/live.${pkgver}.tar.gz)
sha256sums=(44eb6ae4ae02ef68a5028d9fc8b70c45b9ba45c058f846b68bc4d32c74355f49)

prepare() {
    cd live

    # Fix prefix
    find . -name Makefile.head | xargs sed -e 's|/local||g' -i
}

build() {
    cd live

    sed -E 's|(-DSOCKLEN_T=socklen_t)|\1 -fPIC -DRTSPCLIENT_SYNCHRONOUS_INTERFACE=1|g' -i config.linux-with-shared-libraries

    ./genMakefiles linux-with-shared-libraries

    CXXFLAGS+=' -std=c++20' CC="${CHOST}-gcc" make PREFIX=/usr LIBDIR=/usr/lib64

}

package() {
    cd live

    make DESTDIR=${pkgdir} PREFIX=/usr LIBDIR=/usr/lib64 install
}
