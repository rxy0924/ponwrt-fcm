include $(TOPDIR)/rules.mk

PKG_NAME:=ont-xg040g-fixes
PKG_VERSION:=1.0
PKG_RELEASE:=1
PKG_LICENSE:=GPL-2.0-only

include $(INCLUDE_DIR)/package.mk

define Package/ont-xg040g-fixes
  SECTION:=utils
  CATEGORY:=Utilities
  TITLE:=Nokia XG-040G-MD ONT fixes (IPTV/rtp2httpd/VLAN/2.5G/8188GU)
  DEPENDS:=@TARGET_airoha_an7581
endef

define Package/ont-xg040g-fixes/description
  Persistent, sysupgrade-safe fixes for Nokia XG-040G-MD on PonWrt-FCM:
  IPTV VLAN/bridge + rtp2httpd defaults, 2.5G lan1 link self-heal,
  dnsmasq duplicate-keyword cleanup, and RTL8188GU USB WiFi CD-ROM modeswitch.
endef

define Package/ont-xg040g-fixes/conffiles
/etc/iptv.nft
endef

define Build/Compile
endef

define Package/ont-xg040g-fixes/install
	$(INSTALL_DIR) $(1)/etc/init.d $(1)/etc/uci-defaults $(1)/etc/hotplug.d/usb
	$(INSTALL_BIN) ./files/etc/init.d/ont-xg040g-fixes $(1)/etc/init.d/ont-xg040g-fixes
	$(INSTALL_BIN) ./files/etc/uci-defaults/99-xg040g-fixes $(1)/etc/uci-defaults/99-xg040g-fixes
	$(INSTALL_BIN) ./files/etc/hotplug.d/usb/25-rtl8188gu $(1)/etc/hotplug.d/usb/25-rtl8188gu
	$(INSTALL_CONF) ./files/etc/iptv.nft $(1)/etc/iptv.nft
	$(INSTALL_CONF) ./files/etc/usb-mode-8188gu.json $(1)/etc/usb-mode-8188gu.json
endef

$(eval $(call BuildPackage,ont-xg040g-fixes))
