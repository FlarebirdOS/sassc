pkgname=sassc
pkgver=3.6.2
pkgrel=1
pkgdesc="C implementation of Sass CSS preprocessor"
arch=('x86_64')
url="https://sass-lang.com"
license=('MIT')
depends=('libsass')
source=(https://github.com/sass/sassc/archive/${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(608dc9002b45a91d11ed59e352469ecc05e4f58fc1259fc9a9f5b8f0f8348a03)

prepare() {
    cd ${pkgname}-${pkgver}

    autoreconf -i
}

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}