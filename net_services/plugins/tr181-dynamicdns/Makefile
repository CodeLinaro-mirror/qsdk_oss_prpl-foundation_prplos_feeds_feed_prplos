# WARNING: Automatically generated file using BAF (Build system Agnostic File) tooling (version v2.39.3)
# WARNING: You should contribute changes to https://gitlab.com/prpl-foundation/components/core/plugins/tr181-dynamicdns/-/blob/main/baf.yml instead
include $(TOPDIR)/rules.mk

PKG_NAME:=tr181-dynamicdns
PKG_VERSION:=v1.17.0
SHORT_DESCRIPTION:=DynamicDNS plugin

PKG_SOURCE:=tr181-dynamicdns-v1.17.0.tar.gz
PKG_SOURCE_URL:=https://gitlab.com/prpl-foundation/components/core/plugins/tr181-dynamicdns/-/archive/v1.17.0
PKG_HASH:=b049e15d7d61c8c26d5c79380ffcc095b929473fcefd971af454a9fc063dd8a1
PKG_BUILD_DIR:=$(BUILD_DIR)/tr181-dynamicdns-v1.17.0
PKG_MAINTAINER:=Soft At Home <support.opensource@softathome.com>
PKG_LICENSE:=BSD-2-Clause-Patent
PKG_LICENSE_FILES:=LICENSE

COMPONENT:=tr181-dynamicdns

PKG_RELEASE:=1

define SAHInit/Install
	install -d $(1)/etc/rc.d/
ifneq ($(CONFIG_PACKAGE_procd),y)
	ln -sfr $(1)/etc/init.d/$(COMPONENT) $(1)/etc/rc.d/S$(CONFIG_SAH_DYNAMIC_DNS_START_ORDER)$(COMPONENT)
	ln -sfr $(1)/etc/init.d/$(COMPONENT) $(1)/etc/rc.d/K$(CONFIG_SAH_DYNAMIC_DNS_STOP_ORDER)$(COMPONENT)
endif
endef

include $(INCLUDE_DIR)/package.mk

define Package/$(PKG_NAME)
  CATEGORY:=prpl Foundation
  SUBMENU:=TR-181 Managers
  TITLE:=$(SHORT_DESCRIPTION)
  URL:=https://gitlab.com/prpl-foundation/components/core/plugins/tr181-dynamicdns
  DEPENDS += +libamxc
  DEPENDS += +libamxb
  DEPENDS += +libamxj
  DEPENDS += +libamxp
  DEPENDS += +libamxd
  DEPENDS += +libamxo
  DEPENDS += +libamxm
  DEPENDS += +libsahtrace
  DEPENDS += +mod-dmext
  DEPENDS += +libnetmodel
  DEPENDS += +wget
  DEPENDS += +ca-certificates
  DEPENDS += +curl
  DEPENDS += +ca-bundle
  DEPENDS += +openssl-util
  DEPENDS += +bind-libs
  DEPENDS += +bind-client
  DEPENDS += +ddns-scripts
  DEPENDS += +ddns-scripts_no-ip_com
  DEPENDS += +ddns-scripts_cloudflare.com-v4
  DEPENDS += +ddns-scripts_nsupdate
  DEPENDS += +ddns-scripts_godaddy.com-v1
  DEPENDS += +ddns-scripts_freedns_42_pl
  DEPENDS += +ddns-scripts_route53-v1
  DEPENDS += +rpcd
  MENU:=1
endef

define Package/$(PKG_NAME)/description
	DynamicDNS plugin
endef

define Build/Compile
	$(call Build/Compile/Default, STAGINGDIR=$(STAGING_DIR) CONFIGDIR=$(STAGING_DIR) PKG_CONFIG_PATH=$(STAGING_DIR)/usr/lib/pkgconfig LIBDIR=/usr/lib INSTALL_LIB_DIR=/lib INSTALL_BIN_DIR=/bin RAW_VERSION=$(PKG_VERSION) HARDCO_HAL_DIR=$(STAGING_DIR)/usr/include PKG_CONFIG=$(PKG_CONFIG) CONFIG_PACKAGE_procd=$(CONFIG_PACKAGE_procd) CONFIG_SAH_DYNAMIC_DNS_START_ORDER=$(CONFIG_SAH_DYNAMIC_DNS_START_ORDER) CONFIG_SAH_DYNAMIC_DNS_STOP_ORDER=$(CONFIG_SAH_DYNAMIC_DNS_STOP_ORDER) CONFIG_SAH_DYNAMIC_DNS_RUN_AS_USER=$(CONFIG_SAH_DYNAMIC_DNS_RUN_AS_USER) CONFIG_SAH_DYNAMIC_DNS_RUN_AS_GROUP=$(CONFIG_SAH_DYNAMIC_DNS_RUN_AS_GROUP) CONFIG_SAH_DYNAMIC_DNS_BACKUPRESTORE_ORDER=$(CONFIG_SAH_DYNAMIC_DNS_BACKUPRESTORE_ORDER) CONFIG_SAH_DYNAMIC_DNS_DEBUGINFO_ORDER=$(CONFIG_SAH_DYNAMIC_DNS_DEBUGINFO_ORDER))
endef

define Build/Install
	$(call Build/Install/Default, install INSTALL=install D=$(PKG_INSTALL_DIR) DEST=$(PKG_INSTALL_DIR) STAGINGDIR=$(STAGING_DIR) CONFIGDIR=$(STAGING_DIR) PV=$(PKG_VERSION) PKG_CONFIG_LIBDIR=$(STAGING_DIR)/usr/lib/pkgconfig LIBDIR=/usr/lib INSTALL_LIB_DIR=/lib INSTALL_BIN_DIR=/bin RAW_VERSION=$(PKG_VERSION) HARDCO_HAL_DIR=$(STAGING_DIR)/usr/include PKG_CONFIG=$(PKG_CONFIG) CONFIG_PACKAGE_procd=$(CONFIG_PACKAGE_procd) CONFIG_SAH_DYNAMIC_DNS_START_ORDER=$(CONFIG_SAH_DYNAMIC_DNS_START_ORDER) CONFIG_SAH_DYNAMIC_DNS_STOP_ORDER=$(CONFIG_SAH_DYNAMIC_DNS_STOP_ORDER) CONFIG_SAH_DYNAMIC_DNS_RUN_AS_USER=$(CONFIG_SAH_DYNAMIC_DNS_RUN_AS_USER) CONFIG_SAH_DYNAMIC_DNS_RUN_AS_GROUP=$(CONFIG_SAH_DYNAMIC_DNS_RUN_AS_GROUP) CONFIG_SAH_DYNAMIC_DNS_BACKUPRESTORE_ORDER=$(CONFIG_SAH_DYNAMIC_DNS_BACKUPRESTORE_ORDER) CONFIG_SAH_DYNAMIC_DNS_DEBUGINFO_ORDER=$(CONFIG_SAH_DYNAMIC_DNS_DEBUGINFO_ORDER))

	$(call SAHInit/Install,$(PKG_INSTALL_DIR))
endef

define Build/InstallDev
	$(call Build/Install/Default, install INSTALL=install D=$(STAGING_DIR) DEST=$(STAGING_DIR) STAGINGDIR=$(STAGING_DIR) CONFIGDIR=$(STAGING_DIR) PV=$(PKG_VERSION) PKG_CONFIG_LIBDIR=$(STAGING_DIR)/usr/lib/pkgconfig LIBDIR=/usr/lib INSTALL_LIB_DIR=/lib INSTALL_BIN_DIR=/bin RAW_VERSION=$(PKG_VERSION) HARDCO_HAL_DIR=$(STAGING_DIR)/usr/include PKG_CONFIG=$(PKG_CONFIG) CONFIG_PACKAGE_procd=$(CONFIG_PACKAGE_procd) CONFIG_SAH_DYNAMIC_DNS_START_ORDER=$(CONFIG_SAH_DYNAMIC_DNS_START_ORDER) CONFIG_SAH_DYNAMIC_DNS_STOP_ORDER=$(CONFIG_SAH_DYNAMIC_DNS_STOP_ORDER) CONFIG_SAH_DYNAMIC_DNS_RUN_AS_USER=$(CONFIG_SAH_DYNAMIC_DNS_RUN_AS_USER) CONFIG_SAH_DYNAMIC_DNS_RUN_AS_GROUP=$(CONFIG_SAH_DYNAMIC_DNS_RUN_AS_GROUP) CONFIG_SAH_DYNAMIC_DNS_BACKUPRESTORE_ORDER=$(CONFIG_SAH_DYNAMIC_DNS_BACKUPRESTORE_ORDER) CONFIG_SAH_DYNAMIC_DNS_DEBUGINFO_ORDER=$(CONFIG_SAH_DYNAMIC_DNS_DEBUGINFO_ORDER))
	$(call SAHInit/Install,$(STAGING_DIR))
endef

define Package/$(PKG_NAME)/install
	$(CP) $(PKG_INSTALL_DIR)/* $(1)/
	if [ -d ./files ]; then \
		$(CP) ./files/* $(1)/; \
	fi
	find $(1) -name *.a -exec rm {} +;
	find $(1) -name *.h -exec rm {} +;
	find $(1) -name *.pc -exec rm {} +;
	rm $(1)/usr/bin/$(PKG_NAME)
endef

define Package/$(PKG_NAME)/config
	source "$(SOURCE)/Config.in"
endef

$(eval $(call BuildPackage,$(PKG_NAME)))
