pkgname=cudnn
pkgver=9.13.1.26
_cudaver=13
pkgrel=1
pkgdesc="NVIDIA CUDA Deep Neural Network library"
arch=('x86_64')
url="https://developer.nvidia.com/cuDNN"
license=('LicenseRef-NVIDIA-cuDNN')
depends=(
    "cuda>=${_cudaver}"
    'glibc'
    'gcc-libs'
    'zlib'
)
options=('!strip' 'staticlibs')
source=(https://developer.download.nvidia.cn/compute/cudnn/redist/cudnn/linux-x86_64/cudnn-linux-x86_64-${pkgver}_cuda${_cudaver}-archive.tar.xz)
sha256sums=(114cdfd8173bc49449a4b570323e4a9a9bc2ad2766abc4cd3d63f5cd208e3804)

package() {
    cd cudnn-linux-x86_64-${pkgver}_cuda${_cudaver}-archive

    install -vdm755 ${pkgdir}/usr/lib64

    cp -rv lib ${pkgdir}/usr/lib64
    cp -rv include ${pkgdir}/usr
}
