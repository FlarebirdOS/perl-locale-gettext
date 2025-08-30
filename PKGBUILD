pkgname=perl-locale-gettext
pkgver=1.07
pkgrel=1
pkgdesc="Permits access from Perl to the gettext() family of functions"
arch=('x86_64')
url="https://search.cpan.org/dist/Locale-gettext"
license=(
    'GPL-1.0-or-later'
    'Artistic-1.0-Perl'
)
depends=(
    'gettext'
    'perl'
)
options=('!emptydirs')
source=(https://search.cpan.org/CPAN/authors/id/P/PV/PVANDRY/Locale-gettext-${pkgver}.tar.gz)
sha256sums=(909d47954697e7c04218f972915b787bd1244d75e3bd01620bc167d5bbc49c15)

build() {
    cd Locale-gettext-${pkgver}

    perl Makefile.PL

    make
}

package() {
    cd Locale-gettext-${pkgver}

    make DESTDIR=${pkgdir} install
}

