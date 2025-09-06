pkgname=libburn
pkgver=1.5.6
pkgrel=1
pkgdesc="Library for reading, mastering and writing optical discs"
arch=('x86_64')
url="https://dev.lovelyhq.com/libburnia"
license=('GPL-2.0-or-later')
depends=('glibc')
options=('!emptydirs')
source=(https://files.libburnia-project.org/releases/${pkgname}-${pkgver}.tar.gz
    libburn-1.5.6-c23.patch::https://dev.lovelyhq.com/libburnia/libburn/commit/d537f9dd35282df834a311ead5f113af67d223b3.patch)
sha256sums=(7295491b4be5eeac5e7a3fb2067e236e2955ffdc6bbd45f546466edee321644b
    3f1d1d52a71998b6765345b30a4d53a36bf19ae7801655ca95ac1585d5021879)

prepare() {
    cd ${pkgname}-${pkgver/.pl01/}

    patch -Np1 -i ${srcdir}/libburn-1.5.6-c23.patch

    autoreconf -fvi
}
build() {
    cd ${pkgname}-${pkgver/.pl01/}

    local configure_args=(
        --disable-static
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver/.pl01/}

    make DESTDIR=${pkgdir} install
}

