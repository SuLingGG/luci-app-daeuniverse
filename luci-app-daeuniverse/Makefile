# Copyright (C) 2016 Openwrt.org
# Copyright (C) 2026 QiuSimons <https://github.com/QiuSimons>
#
# This is free software, licensed under the Apache License, Version 2.0 .
#

include $(TOPDIR)/rules.mk

PKG_NAME:=luci-app-daeuniverse
PKG_VERSION:=2.0.1
PKG_RELEASE:=1

LUCI_TITLE:=LuCI support for DAE Universe (honk / dae)
LUCI_PKGARCH:=all
# honk and dae are optional runtime cores: install either package (or both)
# separately. This app must not pull in a core as a hard dependency.
LUCI_DEPENDS:=@(aarch64||x86_64) \
	+luci-base +unzip +curl

define Package/luci-app-daeuniverse/conffiles
/etc/config/daeuniverse
/etc/daeuniverse/honk/config.dae
/etc/daeuniverse/honk/config.d/api.dae
/etc/daeuniverse/honk/config.d/dns.dae
/etc/daeuniverse/honk/config.d/node.dae
/etc/daeuniverse/honk/config.d/route.dae
/etc/daeuniverse/dae/config.dae
/etc/daeuniverse/dae/api.dae
/etc/daeuniverse/dae/config.d/global.dae
/etc/daeuniverse/dae/config.d/dns.dae
/etc/daeuniverse/dae/config.d/node.dae
/etc/daeuniverse/dae/config.d/subscription.dae
/etc/daeuniverse/dae/config.d/group.dae
/etc/daeuniverse/dae/config.d/routing.dae
endef

include $(TOPDIR)/feeds/luci/luci.mk

# call BuildPackage - OpenWrt buildroot signature
