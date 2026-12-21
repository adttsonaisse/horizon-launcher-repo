# Maintainer: adttsonaisse <adttsonaisse@users.noreply.github.com>
pkgname=horizon-launcher-bin
epoch=1
pkgver=0.2.111
pkgrel=1
pkgdesc='Horizon is Minecraft Java Edition rewritten in Rust'
arch=('x86_64')
url='https://playhorizon.dev'
license=('MIT' 'OFL-1.1')
depends=(
  'bash'
  'glibc'
  'libgcc'
  'libxcb'
  'libxkbcommon'
  'libxkbcommon-x11'
  'systemd-libs'
  'wayland'
  'vulkan-icd-loader'
  'hicolor-icon-theme'
  'xdg-utils'
)
optdepends=(
  'jdk25-openjdk: Java 25 JDK for preparing game resources'
  'python: preparation of older Horizon releases'
  'vulkan-driver: Vulkan graphics driver for the launcher and game'
  'gnome-keyring: persist Microsoft sign-in through Secret Service'
  'kwallet: alternative Secret Service provider for Microsoft sign-in'
)
provides=("horizon-launcher=${pkgver}")
conflicts=('horizon-launcher')
options=('!strip' '!debug')
source=(
  "horizon-launcher-${pkgver}-linux-x86_64.tar.gz::https://github.com/horizon-rust/horizon/releases/download/launcher@${pkgver}/horizon-launcher-linux-x86_64.tar.gz"
  'horizon-launcher.sh'
  'horizon-launcher.desktop'
  'horizon.desktop'
  'horizon.svg'
  'LICENSE'
  'LICENSE.packaging'
  'OFL-Geist.txt'
)
sha256sums=(
  'SKIP'
  'SKIP'
  'SKIP'
  'SKIP'
  'SKIP'
  'SKIP'
  'SKIP'
  'SKIP'
)

package() {
  install -Dm755 "${srcdir}/horizon-launcher" "${pkgdir}/usr/lib/horizon-launcher/horizon-launcher"
  install -Dm755 "${srcdir}/horizon-launcher.sh" "${pkgdir}/usr/bin/horizon-launcher"
  install -Dm644 "${srcdir}/horizon-launcher.desktop" "${pkgdir}/usr/share/applications/horizon-launcher.desktop"
  install -Dm644 "${srcdir}/horizon.desktop" "${pkgdir}/usr/share/applications/horizon.desktop"
  install -Dm644 "${srcdir}/horizon.svg" "${pkgdir}/usr/share/icons/hicolor/scalable/apps/horizon.svg"
  install -Dm644 "${srcdir}/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
  install -Dm644 "${srcdir}/LICENSE.packaging" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE.packaging"
  install -Dm644 "${srcdir}/OFL-Geist.txt" "${pkgdir}/usr/share/licenses/${pkgname}/OFL-Geist.txt"
}
