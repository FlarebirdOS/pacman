pkgname=pacman
pkgver=7.0.0
pkgrel=2
pkgdesc="A library-based package manager with dependency support"
arch=('x86_64')
url="https://www.archlinux.org/pacman/"
license=('GPL-2.0-or-later')
groups=('base' 'base-devel')
depends=(
    'bash'
    'coreutils'
    'curl'
    'gawk'
    'gettext'
    'glibc'
    'gnupg'
    'gpgme'
    'grep'
    'libarchive'
    'openssl'
    'systemd'
)
makedepends=(
    'doxygen'
    'meson'
    'python-asciidoc'
)
backup=(
    etc/pacman.conf
    etc/makepkg.conf
    etc/makepkg.conf.d/flarebird-build-options.conf
    etc/makepkg.conf.d/rust.conf
)
source=(https://gitlab.archlinux.org/pacman/pacman/-/releases/v${pkgver}/downloads/${pkgname}-${pkgver}.tar.xz
    works_with_flarebird.patch)
sha256sums=(61cbd445d1381b4b184bc7c4e2791f07a79f0f2807b7c600399d0d08e8cd28cf
    4c73e04b4ad4df06cf638c324ff9fad63ab5607451eb1d9375a93c57adb1b843)

prepare() {
    cd ${pkgname}-${pkgver}

    patch -Np1 -i ${srcdir}/works_with_flarebird.patch
}

build() {
    cd ${pkgname}-${pkgver}

    local meson_args=(
        -Ddoc=enabled
        -Ddoxygen=enabled
        -Dscriptlet-shell=/usr/bin/bash
        -Dldconfig=/usr/sbin/ldconfig
        -Dpkg-ext=.pkg.tar.zst
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}-${pkgver}

    ${meson_install} ${pkgdir}

    install -Dm644 /dev/stdin ${pkgdir}/etc/pacman.d/mirrorlist << "EOF"
##
## Flarebird Linux repository mirrorlist
## Generated on 2025-08-29
##

Server = http://172.17.5.214/Flarebird/$repo/os/$arch
Server = http://100.91.177.6/Packages/$repo/os/$arch
EOF
}
