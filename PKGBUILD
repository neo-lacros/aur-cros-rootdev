# Maintainer: ChromiumOS Arch Decoupling Project

pkgname=cros-rootdev
pkgver=0.0.1.52
pkgrel=1
pkgdesc='ChromiumOS root block device discovery tool and library (librootdev)'
arch=('x86_64')
url='https://chromium.googlesource.com/chromiumos/third_party/rootdev'
license=('BSD-3-Clause')
depends=('glibc')
makedepends=('git')

_local_src_dir=""

_resolve_local_src() {
  _local_src_dir=""
  if [[ -n "${CROS_LOCAL_SRC:-}" ]]; then
    if [[ -d "${CROS_LOCAL_SRC}/tree/src/third_party/rootdev" ]]; then
      _local_src_dir="${CROS_LOCAL_SRC}/tree/src/third_party/rootdev"
    elif [[ -d "${CROS_LOCAL_SRC}/src/third_party/rootdev" ]]; then
      _local_src_dir="${CROS_LOCAL_SRC}/src/third_party/rootdev"
    elif [[ -d "${CROS_LOCAL_SRC}/third_party/rootdev" ]]; then
      _local_src_dir="${CROS_LOCAL_SRC}/third_party/rootdev"
    fi
  fi
}

_resolve_local_src
if [[ -n "${_local_src_dir}" ]]; then
  source=()
  sha256sums=()
else
  source=(
    'rootdev::git+https://chromium.googlesource.com/chromiumos/third_party/rootdev.git#branch=main'
  )
  sha256sums=('SKIP')
fi

prepare() {
  local src_dir="${srcdir}/rootdev"
  _resolve_local_src
  if [[ -n "${_local_src_dir}" ]]; then
    src_dir="${_local_src_dir}"
  fi

  rm -rf "${srcdir}/work"
  mkdir -p "${srcdir}/work"
  tar -C "${src_dir}" --exclude='./.git' -cf - . | tar -C "${srcdir}/work" -xf -
}

build() {
  cd "${srcdir}/work"
  rm -rf "${srcdir}/out"
  mkdir -p "${srcdir}/out"

  make -j"$(nproc)" -C "${srcdir}/work" OUT="${srcdir}/out" all
}

check() {
  cd "${srcdir}/work"

  # CLI help smoke test
  LD_LIBRARY_PATH="${srcdir}/out" "${srcdir}/out/rootdev" -h >/dev/null

  # Library API smoke test (rootdev_test.sh requires root for mknod, so test APIs directly)
  rm -rf "${srcdir}/check_inc"
  mkdir -p "${srcdir}/check_inc/rootdev"
  cp -a "${srcdir}/work/rootdev.h" "${srcdir}/check_inc/rootdev/rootdev.h"

  cat > "${srcdir}/check_rootdev.c" <<'EOF'
#include <rootdev/rootdev.h>
#include <stdio.h>
#include <string.h>

int main(void) {
  char buf[64];
  const char *part;

  snprintf(buf, sizeof(buf), "nvme0n1p3");
  part = rootdev_get_partition(buf, strlen(buf));
  if (!part || strcmp(part, "3") != 0)
    return 1;
  rootdev_strip_partition(buf, sizeof(buf));
  if (strcmp(buf, "nvme0n1") != 0)
    return 2;

  snprintf(buf, sizeof(buf), "dm-0");
  rootdev_strip_partition(buf, sizeof(buf));
  if (strcmp(buf, "dm-0") != 0)
    return 3;

  snprintf(buf, sizeof(buf), "sda2");
  rootdev_strip_partition(buf, sizeof(buf));
  if (strcmp(buf, "sda") != 0)
    return 4;

  return 0;
}
EOF

  ${CC:-gcc} -Wall -Wextra -I"${srcdir}/check_inc" "${srcdir}/check_rootdev.c" \
    -L"${srcdir}/out" -lrootdev -Wl,-rpath,"${srcdir}/out" \
    -o "${srcdir}/check_rootdev"
  "${srcdir}/check_rootdev"
}

package() {
  install -Dm755 "${srcdir}/out/rootdev" "${pkgdir}/usr/bin/rootdev"
  install -Dm755 "${srcdir}/out/librootdev.so.1.0" "${pkgdir}/usr/lib/librootdev.so.1.0"
  ln -s librootdev.so.1.0 "${pkgdir}/usr/lib/librootdev.so.1"
  ln -s librootdev.so.1.0 "${pkgdir}/usr/lib/librootdev.so"
  install -Dm644 "${srcdir}/work/rootdev.h" "${pkgdir}/usr/include/rootdev/rootdev.h"
  install -Dm644 "${srcdir}/work/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
