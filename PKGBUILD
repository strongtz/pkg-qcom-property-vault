# Maintainer: Your Name <your.email@example.com>
# Upstream: https://git.codelinaro.org/clo/le/le-utils

pkgname=qcom-property-vault
pkgver=1.1.0
pkgrel=1
pkgdesc="Property vault management (Qualcomm le-utils)"
arch=('aarch64')
url="https://git.codelinaro.org/clo/le/le-utils"
license=('BSD-3-Clause-Clear')
depends=('glib2' 'systemd')
makedepends=('git' 'autoconf' 'automake' 'libtool' 'pkg-config')
install=qcom-property-vault.install
source=("git+https://git.codelinaro.org/clo/le/le-utils#commit=e53fdf412ac7724af7ec9939674f5357606f7c5b"
        "3fea52e052548083f3e7850bb2e6cb32e0ed5578.patch")
sha256sums=('SKIP' 'SKIP')

prepare() {
  cd le-utils
  git reset --hard HEAD
  git clean -fd
  patch -Np1 -i "$srcdir/3fea52e052548083f3e7850bb2e6cb32e0ed5578.patch"
  cd property-vault
  autoreconf -fi
}

build() {
  cd le-utils/property-vault
  ./configure \
    --prefix=/usr \
    --with-systemdunitdir=/usr/lib/systemd/system \
    --with-tmpfilesdir=/usr/lib/tmpfiles.d
  make
}

package() {
  cd le-utils/property-vault
  make DESTDIR="$pkgdir" install

  # Use debian's property-vault.service, drop persist-property-vault.service
  install -Dm644 debian/property-vault.service "$pkgdir/usr/lib/systemd/system/property-vault.service"
  rm -f "$pkgdir/usr/lib/systemd/system/persist-property-vault.service"

  install -Dm644 /dev/stdin "$pkgdir/usr/lib/tmpfiles.d/property-vault.conf" << 'EOF'
# Create /var/leutils/build.prop to store persist properties
f /var/leutils/build.prop 0644 propertyvault propertyvault -
EOF

  rm -f "$pkgdir"/usr/lib/*.la "$pkgdir"/usr/lib/*.a

  # User for property-vault service
  install -Dm644 /dev/stdin "$pkgdir/usr/lib/sysusers.d/qcom-property-vault.conf" << 'EOF'
u propertyvault - "property vault service user"
EOF
}
