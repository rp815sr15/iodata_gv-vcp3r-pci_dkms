# Maintainer: local build for I-O DATA GV-VCP3R/PCI cx88 DKMS driver
pkgname=cx88-gv-vcp3r-pci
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
source=("${pkgname}-${pkgver}.tar.gz")
sha256sums=('SKIP')

package() {
  install -d "$pkgdir/usr/src/${pkgname}-${pkgver}"
  cp -a "$srcdir/${pkgname}-${pkgver}/." "$pkgdir/usr/src/${pkgname}-${pkgver}/"
}
