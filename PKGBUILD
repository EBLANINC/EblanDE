# Maintainer: msh <msh356@yandex.by>
pkgname=eblande-session
pkgver=0.1
pkgrel=1
pkgdesc="Next-generation domestic desktop"
arch=('x86_64')
url="https://example.com/EblanDE"
license=('GPL')
depends=('openbox' 'pcmanfm' 'tint2' 'dunst' 'flameshot' 'xdialog' 'bash' 'mousepad' 'lxappearance-obconf-gtk3' 'obconf-qt')
source=(
    "eblan-autostart"
    "eblande-session"
    "eblande.desktop"
)
sha256sums=('SKIP' 'SKIP' 'SKIP')

package() {
    install -Dm755 "eblan-autostart" "$pkgdir/usr/bin/eblan-autostart"
    install -Dm755 "eblande-session" "$pkgdir/usr/bin/eblande-session"
    install -Dm644 "eblande.desktop" "$pkgdir/usr/share/xsessions/eblande.desktop"
}
