# iwrt-build — ImmortalWrt x86_64 (openwrt-25.12) GitHub Actions source build

Custom firmware for VM soft-router (legacy BIOS, ext4-combined). Built from
immortalwrt@openwrt-25.12 pinned to a recorded commit; feeds pinned in the workflow.
No secrets in this repo.

## Keep (confirmed 2026-12-12)
- HomeProxy (luci-app-homeproxy + sing-box + xray-core)
- EasyTier (easytier-core + luci-app-easytier from official EasyTier org repo, injected as local feed)
- ZeroTier (zerotier + luci-app-zerotier)
- rtp2httpd (+luci-app-rtp2httpd), vnstat2 (+luci-app-vnstat2), vlmcsd (+luci-app-vlmcsd)
- cf_ddns.sh (files/etc/cf_ddns.sh, token injected at runtime only)
- Themes vantage/7dollar, dnsmasq-full, fullcone, bash/curl/jq/htop/iperf3/tcpdump/ethtool, luci-app-package-manager
- uhttpd 8073/4430 self-signed, Dropbear 2273

## Delete (do NOT build, do not migrate)
daed (+dae), NullPrivate, acme, gost, upnp, sqm
Pending user decision: netqmon (default OFF), chinadns-ng (default OFF)

## Build
Push to main or run workflow manually (workflow_dispatch). Artifact + Release
immortalwrt-x86-64-