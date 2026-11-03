# WARNING: Automatically generated file using BAF (Build system Agnostic File) tooling (version v2.39.3)
# WARNING: You should contribute changes to https://gitlab.com/prpl-foundation/components/core/plugins/tr181-routing/-/blob/main/baf.yml instead
include $(TOPDIR)/rules.mk

PKG_NAME:=routing-manager
PKG_VERSION:=v1.38.2
SHORT_DESCRIPTION:=Implementation of Device

PKG_SOURCE:=tr181-routing-v1.38.2.tar.gz
PKG_SOURCE_URL:=https://gitlab.com/prpl-foundation/components/core/plugins/tr181-routing/-/archive/v1.38.2
PKG_HASH:=ed7ba775e7ab4d44e6d0631344a618877484ebd829fc7b4b255c4e40ca69c1ea
PKG_BUILD_DIR:=$(BUILD_DIR)/tr181-routing-v1.38.2
PKG_MAINTAINER:=Soft At Home <support.opensource@softathome.com>
PKG_LICENSE:=BSD-2-Clause-Patent
PKG_LICENSE_FILES:=LICENSE

COMPONENT:=routing-manager

PKG_RELEASE:=1
PKG_BUILD_DEPENDS += libamxj

define SAHInit/Install
	install -d $(1)/etc/rc.d/
ifneq ($(CONFIG_PACKAGE_procd),y)
	ln -sfr $(1)/etc/init.d/$(COMPONENT) $(1)/etc/rc.d/S$(CONFIG_SAH_AMX_TR181_ROUTING_START_ORDER)$(COMPONENT)
	ln -sfr $(1)/etc/init.d/$(COMPONENT) $(1)/etc/rc.d/K$(CONFIG_SAH_AMX_TR181_ROUTING_STOP_ORDER)$(COMPONENT)
endif
endef

include $(INCLUDE_DIR)/package.mk

define Package/$(PKG_NAME)
  CATEGORY:=prpl Foundation
  SUBMENU:=Ambiorix
  TITLE:=$(SHORT_DESCRIPTION)
  URL:=https://gitlab.com/prpl-foundation/components/core/plugins/tr181-routing
  DEPENDS += +amxrt
  DEPENDS += +libamxc
  DEPENDS += +libamxd
  DEPENDS += +libamxp
  DEPENDS += +libamxb
  DEPENDS += +libamxo
  DEPENDS += +libamxm
  DEPENDS += +libamxrt
  DEPENDS += +libamxs
  DEPENDS += +libsahtrace
  DEPENDS += +mod-dmext
  DEPENDS += +mod-netmodel
  DEPENDS += +libnetmodel
  DEPENDS += +libdhcpoptions
  DEPENDS += +rpcd
  DEPENDS += +libnl-core
  DEPENDS += +libnl-route
  DEPENDS += +libipat
  MENU:=1
endef

define Package/$(PKG_NAME)/description
	Implementation of Device.Routing of the TR-181 datamodel
endef

define Build/Compile
	$(call Build/Compile/Default, STAGINGDIR=$(STAGING_DIR) CONFIGDIR=$(STAGING_DIR) PKG_CONFIG_PATH=$(STAGING_DIR)/usr/lib/pkgconfig LIBDIR=/usr/lib INSTALL_LIB_DIR=/lib INSTALL_BIN_DIR=/bin RAW_VERSION=$(PKG_VERSION) HARDCO_HAL_DIR=$(STAGING_DIR)/usr/include PKG_CONFIG=$(PKG_CONFIG) CONFIG_SAH_AMX_TR181_ROUTING_RUN_AS_USER=$(CONFIG_SAH_AMX_TR181_ROUTING_RUN_AS_USER) CONFIG_SAH_AMX_TR181_ROUTING_RUN_AS_GROUP=$(CONFIG_SAH_AMX_TR181_ROUTING_RUN_AS_GROUP) CONFIG_SAH_AMX_TR181_ROUTING_ROUTER_DISCOVERY=$(CONFIG_SAH_AMX_TR181_ROUTING_ROUTER_DISCOVERY) CONFIG_SAH_AMX_TR181_ROUTING_START_ORDER=$(CONFIG_SAH_AMX_TR181_ROUTING_START_ORDER) CONFIG_SAH_AMX_TR181_ROUTING_STOP_ORDER=$(CONFIG_SAH_AMX_TR181_ROUTING_STOP_ORDER) CONFIG_PACKAGE_procd=$(CONFIG_PACKAGE_procd))
endef

define Build/Install
	$(call Build/Install/Default, install INSTALL=install D=$(PKG_INSTALL_DIR) DEST=$(PKG_INSTALL_DIR) STAGINGDIR=$(STAGING_DIR) CONFIGDIR=$(STAGING_DIR) PV=$(PKG_VERSION) PKG_CONFIG_LIBDIR=$(STAGING_DIR)/usr/lib/pkgconfig LIBDIR=/usr/lib INSTALL_LIB_DIR=/lib INSTALL_BIN_DIR=/bin RAW_VERSION=$(PKG_VERSION) HARDCO_HAL_DIR=$(STAGING_DIR)/usr/include PKG_CONFIG=$(PKG_CONFIG) CONFIG_SAH_AMX_TR181_ROUTING_RUN_AS_USER=$(CONFIG_SAH_AMX_TR181_ROUTING_RUN_AS_USER) CONFIG_SAH_AMX_TR181_ROUTING_RUN_AS_GROUP=$(CONFIG_SAH_AMX_TR181_ROUTING_RUN_AS_GROUP) CONFIG_SAH_AMX_TR181_ROUTING_ROUTER_DISCOVERY=$(CONFIG_SAH_AMX_TR181_ROUTING_ROUTER_DISCOVERY) CONFIG_SAH_AMX_TR181_ROUTING_START_ORDER=$(CONFIG_SAH_AMX_TR181_ROUTING_START_ORDER) CONFIG_SAH_AMX_TR181_ROUTING_STOP_ORDER=$(CONFIG_SAH_AMX_TR181_ROUTING_STOP_ORDER) CONFIG_PACKAGE_procd=$(CONFIG_PACKAGE_procd))

	$(call SAHInit/Install,$(PKG_INSTALL_DIR))
endef

define Build/InstallDev
	$(call Build/Install/Default, install INSTALL=install D=$(STAGING_DIR) DEST=$(STAGING_DIR) STAGINGDIR=$(STAGING_DIR) CONFIGDIR=$(STAGING_DIR) PV=$(PKG_VERSION) PKG_CONFIG_LIBDIR=$(STAGING_DIR)/usr/lib/pkgconfig LIBDIR=/usr/lib INSTALL_LIB_DIR=/lib INSTALL_BIN_DIR=/bin RAW_VERSION=$(PKG_VERSION) HARDCO_HAL_DIR=$(STAGING_DIR)/usr/include PKG_CONFIG=$(PKG_CONFIG) CONFIG_SAH_AMX_TR181_ROUTING_RUN_AS_USER=$(CONFIG_SAH_AMX_TR181_ROUTING_RUN_AS_USER) CONFIG_SAH_AMX_TR181_ROUTING_RUN_AS_GROUP=$(CONFIG_SAH_AMX_TR181_ROUTING_RUN_AS_GROUP) CONFIG_SAH_AMX_TR181_ROUTING_ROUTER_DISCOVERY=$(CONFIG_SAH_AMX_TR181_ROUTING_ROUTER_DISCOVERY) CONFIG_SAH_AMX_TR181_ROUTING_START_ORDER=$(CONFIG_SAH_AMX_TR181_ROUTING_START_ORDER) CONFIG_SAH_AMX_TR181_ROUTING_STOP_ORDER=$(CONFIG_SAH_AMX_TR181_ROUTING_STOP_ORDER) CONFIG_PACKAGE_procd=$(CONFIG_PACKAGE_procd))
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
