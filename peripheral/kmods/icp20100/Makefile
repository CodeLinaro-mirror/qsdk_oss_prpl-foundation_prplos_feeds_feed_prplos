include $(TOPDIR)/rules.mk
include $(INCLUDE_DIR)/kernel.mk

PKG_NAME:=icp20100
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://gitlab.com/prpl-foundation/components/core/kmodules/icp20100.git
PKG_SOURCE_DATE:=2026-12-10
PKG_SOURCE_VERSION:=0531cfd26fbd6b838669b02d758ed38d15c64d52
PKG_MIRROR_HASH:=ce528483c0c479c4b7108835b7a5e7f600601a3f54e903b2bb27343430c81684

PKG_LICENSE:=GPL-2.0-only
PKG_LICENSE_FILES:=COPYING LICENSES/GPL-2.0-only.txt
PKG_EXTMOD_SUBDIRS:=drivers/iio/pressure

include $(INCLUDE_DIR)/package.mk

define KernelPackage/iio-icp20100
  SUBMENU:=Industrial I/O Modules
  TITLE:=InvenSense ICP-20100 pressure sensor driver
  DEPENDS:=+kmod-iio-core +kmod-regmap-i2c +kmod-i2c-core
  FILES:=$(PKG_BUILD_DIR)/drivers/iio/pressure/icp20100.ko
  AUTOLOAD:=$(call AutoProbe,icp20100)
endef

define KernelPackage/iio-icp20100/description
  Support for InvenSense ICP-20100 I2C pressure and temperature sensors.
endef

define Build/Compile
	$(KERNEL_MAKE) M="$(PKG_BUILD_DIR)/drivers/iio/pressure" modules
endef

$(eval $(call KernelPackage,iio-icp20100))
