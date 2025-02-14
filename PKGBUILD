# Maintainer: John Sanpe <sanpeqf@gmail.com>
# Maintainer: BigfootACA <bigfoot@classfun.cn>

pkgname=sdbd-git
_gitname=sdbd
pkgver=v0.2.r3.g6355c44
pkgrel=2
pkgdesc="Simple Debug Bridge Daemon"
arch=(x86_64 i686 pentium4 arm armv6h armv7h aarch64)
url="https://github.com/openbfdev/sdbd.git"
_branch="devel"
license=('GPL-3.0-or-later')
depends=('bfenv-devel' 'bfdev-devel')
makedepends=('git' 'gcc' 'fakeroot')
optdepends=(
	"systemd-gadget: for USB gadget setup"
)
source=(
	"${_gitname}::git+https://gitea.classfun.cn:4443/mirrors/sdbd.git#branch=${_branch}"
	adbd
	sdbd.service
	dev-usb-ffs-adb.mount
)
md5sums=('SKIP'
         'faa5904d3c8616056b1aa4f7632f5e47'
         '33043b84749a1f118c2835edfc5e5548'
         '28822e721b4132546b296ee7731b636b')
sha256sums=('SKIP'
            '2400b8efaa974507f837f9e683a34926e0e3dfc4784d32fec5ef9389e6dd2b5d'
            'bb7724c9679d6732da2d043de19bf0860a016d4d3be5dc22ae82ed9388194197'
            '4c42a02197f868335ba1c613ffd8388dc40f019b372acf3936c0a01496b3f649')
sha512sums=('SKIP'
            '95e6fbe162a90eaef43606572f4c82d1f78ab890a027ad45fe4ea0b4886325b8aa4c76858ad4dc32a8cdcbe814960145561c862d839f4ee5444092ff3d2d8d80'
            'da776ac811ee2c7e16fe8c48fffbf005d6f5db5f6b5351a3317b2a211e7d60052a96eed2cd158d18928f7509437d5f3a8bfecfc33843f62375e88a39a3ce6aed'
            'e7dffd4785c0c22e7724342e1bdf78e215894b8927362d38505315414e9984ccff83ec7586fe5b1c6e7f618d8f54c6854060c87b533ff70eb2d7ae9e9dbbe87a')
conflicts=(adbd sdbd)
provides=(adbd sdbd)
replaces=(adbd sdbd)

pkgver() {
	cd "${srcdir}/${_gitname}"
	(
		set -o pipefail
		git describe --long 2>/dev/null | sed 's/\([^-]*-g\)/r\1/;s/-/./g' ||
		printf "r%s.%s" "$(git rev-list --count HEAD)" "$(git rev-parse --short HEAD)"
	)
}

build() {
	cd ${_gitname%-git}
	gcc -o sdbd sdbd.c \
		-g -O2 -DDEBUG \
		-Wall -Wextra -Wno-unused-parameter \
	        -Wl,--gc-sections -ffunction-sections -fdata-sections \
	        -lbfenv -lbfdev -lpthread -lutil
}

package() {
	install -Dm755 "${_gitname%-git}/sdbd" "$pkgdir/usr/bin/sdbd"
	install -Dm755 "$srcdir/adbd" "$pkgdir/usr/bin/adbd"
	install -Dm644 "$srcdir/sdbd.service" "$pkgdir/usr/lib/systemd/system/sdbd.service"
	install -Dm644 "$srcdir/dev-usb-ffs-adb.mount" "$pkgdir/usr/lib/systemd/system/dev-usb\\x2dffs-adb.mount"
	ln -s sdbd.service "$pkgdir/usr/lib/systemd/system/adbd.service"
	ln -s sdbd.service "$pkgdir/usr/lib/systemd/system/adbd-usb.service"
}
