pkgname=libplasma
pkgver=6.5.0
pkgrel=1
pkgdesc="Plasma library and runtime components"
arch=('x86_64')
url="https://kde.org/plasma-desktop"
license=('LGPL-2.0-or-later')
groups=('plasma')
depends=(
    'gcc-libs'
    'glibc'
    'plasma-activities'
    'kcolorscheme'
    'kconfig'
    'kcoreaddons'
    'kglobalaccel'
    'kguiaddons'
    'ki18n'
    'kiconthemes'
    'kio'
    'kirigami'
    'knotifications'
    'kpackage'
    'ksvg'
    'kwidgetsaddons'
    'kwindowsystem'
    'libglvnd'
    'libx11'
    'libxcb'
    'qt6-qt5compat'
    'qt6-qtbase'
    'qt6-qtdeclarative'
    'wayland'
)
makedepends=(
    'cmake'
    'doxygen'
    'extra-cmake-modules'
    'kdoctools'
    'plasma-wayland-protocols'
    'qt6-qtdoc'
    'qt6-qttools'
)
source=(https://download.kde.org/stable/plasma/${pkgver}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(bc9f814944731297e17d93d08f1390506c5d9ad55f5a847e0ae50796837b6ce8)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D BUILD_TESTING=OFF
        -D BUILD_QCH=ON
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
