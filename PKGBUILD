pkgname=pacman
pkgver=7.1.0
pkgrel=3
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
    'git'
    'meson'
    'python-asciidoc'
)
backup=(
    etc/pacman.conf
    etc/makepkg.conf
    etc/makepkg.conf.d/flarebird-build-options.conf
    etc/makepkg.conf.d/rust.conf
)
source=(git+https://gitlab.archlinux.org/pacman/pacman#tag=v${pkgver}
    works_with_flarebird.patch)
sha256sums=(74cfd4b6d2b10c742f5a4a7cdaeffb01405ab897b11b80681a9063245113a308
    3d7915eac72d4d8f6615b0af4b82ac7526620935de0f1867e2a5fc2814398861)

pkgver() {
    cd ${pkgname}

    git describe --abbrev=7 --match 'v*' | sed 's/^v//;s/\([^-]*-g\)/r\1/;s/-/./g'
}

prepare() {
    cd ${pkgname}

    git apply -3 ${srcdir}/works_with_flarebird.patch
}

build() {
    cd ${pkgname}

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
    cd ${pkgname}

    ${meson_install} ${pkgdir}

    install -Dm644 /dev/stdin ${pkgdir}/etc/pacman.d/mirrorlist << "EOF"
##
## Flarebird Linux repository mirrorlist
## Generated on 2025-11-04
##

Server = file:///srv/packages/$repo/os/$arch
Server = http://100.91.177.6/Packages/$repo/os/$arch
EOF
}
