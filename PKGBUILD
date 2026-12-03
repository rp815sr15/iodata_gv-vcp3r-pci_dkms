# Maintainer: local build for I-O DATA GV-VCP3R/PCI cx88 DKMS driver
pkgname=cx88-gv_vcp3r_pci-dkms
pkgver=1.0
pkgrel=1
pkgdesc='DKMS cx88 driver with I-O DATA GV-VCP3R/PCI board support'
arch=('x86_64')
url='https://www.kernel.org/'
license=('GPL-2.0-or-later')
depends=('dkms')
optdepends=(
  'linux-headers: headers for the Arch kernel'
  'linux-lts-headers: headers for the LTS kernel'
  'linux-zen-headers: headers for the Zen kernel'
)
source=('kernel_src.zip')
sha256sums=('db2e5ddb5fc2506f14d5c41fa7af80eeea767f81eebc6cd5773439abfa9d3238')

package() {
  install -d "$pkgdir/usr/src/${pkgname}-${pkgver}"
  cp -a "${srcdir}/kernel_src/." "$pkgdir/usr/src/${pkgname}-${pkgver}/"
}
