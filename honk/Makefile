# SPDX-License-Identifier: GPL-2.0-only
#
# Copyright (C) 2026 QiuSimons <https://github.com/QiuSimons>

include $(TOPDIR)/rules.mk

PKG_NAME:=honk
PKG_VERSION:=2026.12.05~40b1fad
PKG_RELEASE:=1

HONK_SRC_URL:=https://github.com/daeuniverse/honk.git
HONK_SRC_VERSION:=40b1fad4c1d9b70487c99e23ad32b7216f59d62e

PKG_LICENSE:=AGPL-3.0-only
PKG_LICENSE_FILES:=LICENSE
PKG_MAINTAINER:=QiuSimons <https://github.com/QiuSimons>

include $(INCLUDE_DIR)/package.mk

HONK_RUST_ARCH_DEPENDS:=@(aarch64||x86_64)

define Package/honk
  SECTION:=net
  CATEGORY:=Network
  SUBMENU:=Web Servers/Proxies
  TITLE:=honk - eBPF transparent proxy engine (dae-compatible)
  URL:=https://github.com/daeuniverse/honk
  DEPENDS:=$(HONK_RUST_ARCH_DEPENDS) \
    +ca-bundle \
    +kmod-sched-core +kmod-sched-bpf +kmod-veth +kmod-nft-queue \
    +v2ray-geoip +v2ray-geosite
endef

define Package/honk/description
  honk is an eBPF transparent proxy core with a native API and dae-compatible syntax.
  The kernel must provide BTF for CO-RE (CONFIG_KERNEL_DEBUG_INFO_BTF=y); the
  vmlinux-btf package is not required. The package installs /usr/bin/honk-core
  for luci-app-daeuniverse.
endef

define Build/Prepare
	mkdir -p "$(PKG_BUILD_DIR)"
endef

define Build/Compile
	"$(CURDIR)/build_honk_core.sh" --if-needed "$(ARCH)" "$(CURDIR)/files/honk-core.bin"
	$(INSTALL_DIR) "$(PKG_INSTALL_DIR)/bin"
	$(INSTALL_BIN) "$(CURDIR)/files/honk-core.bin" "$(PKG_INSTALL_DIR)/bin/honk-core"
endef

define Package/honk/install
	$(INSTALL_DIR) "$(1)/usr/bin"
	$(INSTALL_BIN) "$(PKG_INSTALL_DIR)/bin/honk-core" "$(1)/usr/bin/honk-core"
endef

$(eval $(call BuildPackage,honk))
