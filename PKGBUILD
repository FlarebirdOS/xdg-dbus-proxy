pkgname=xdg-dbus-proxy
pkgver=0.1.6
pkgrel=1
pkgdesc="Filtering proxy for D-Bus connections"
arch=('x86_64')
url="https://github.com/flatpak/xdg-dbus-proxy"
license=('LGPL-2.1-or-later')
depends=(
    'dbus'
    'gcc-libs'
    'glib2'
    'glibc'
)
makedepends=(
    'docbook-xsl'
    'git'
    'meson'
)
source=(git+ssh://git@github.com/flatpak/xdg-dbus-proxy#tag=$pkgver)
sha256sums=(bf8faec9cedf50025079711557677e5eaa016cf599d090d76eab74a7d096ce4f)

build() {
    cd ${pkgname}

    local meson_args=(
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}

    ${meson_install} ${pkgdir}
}
