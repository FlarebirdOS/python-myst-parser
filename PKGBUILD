pkgname=python-myst-parser
pkgver=4.0.1
pkgrel=1
pkgdesc="An extended commonmark compliant parser, with bridges to docutils/sphinx"
arch=('x86_64')
url="https://github.com/executablebooks/MyST-Parser"
license=('MIT')
depends=(
    'python'
    'python-docutils'
    'python-jinja2'
    'python-markdown-it-py'
    'python-mdit-py-plugins'
    'python-pygments'
    'python-sphinx'
    'python-pyyaml'
)
makedepends=(
    'python-build'
    'python-installer'
    'python-flit-core'
    'python-wheel'
)
source=(https://github.com/executablebooks/MyST-Parser/archive/v${pkgver}/MyST-Parser-${pkgver}.tar.gz)
sha256sums=(472eacf90753abcd65739fd1b88f9eb41b14008968f53da23882c4331f36b2b6)

build() {
    cd MyST-Parser-${pkgver}

    python3 -m build --wheel --no-isolation
}

package() {
    cd MyST-Parser-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
