# Aerohive HiveAP 330

## Info

The HiveAP 330 is an 802.11n device sold from 2011 to 2017.

Although these devices are obsolete, they can still be used for
home networking and experiments.

### Features

* CPU: Freescale P1020 Dual-core PowerPC (@533MHz)
* Memory: 256MB (SDRAM) DDR2
* Storage: 64MB NOR Flash
* Network: 2x Gigabit Ethernet ports
* Console: 1x RJ45 Console port
* WiFi:
  * 1x Atheros AR9390 Senao A2HP01 802.11a/b/g/n
  * 1x Atheros AR9390 Senao A5HP01 802.11a/n
* USB: 1x USB 2.0 ports
* Power: 12V, 0.625A via barrel or 802.3af via eth0

## Physical Device Ports

    +---------+----+------+------+
    | RJ45    | DC | ETH1 | ETH0 |
    | CONSOLE | IN | LAN  | WAN  |
    +---------+----+------+------+

## Guides

These guides assume that you are familiar with the Linux command
line and are not afraid of voiding your already expired warranty.

* [Install OpenWRT](OPENWRT/README.md)
* [Install MediaTek MT7915E](MT7915/README.md)
* [Setup B.A.T.M.A.N. Mesh Network](BATMAN/README.md)
* [Rainbow Cycling LED](CYCLING_LED/README.md)

## Hardware Info

* [hwinfo](TXT/hwinfo.txt)
* [lspci](TXT/lspci.txt)
* [lsusb](TXT/lsusb.txt)
* [phy0 - A5HP01](TXT/A5HP01.phy0.txt)
* [phy1 - A2HP01](TXT/A2HP01.phy1.txt)

## Links

* [mass mesh Aerohive AP330](https://massmesh.org/wiki/index.php?title=Aerohive_AP330)
* [OpenWRT - Techdata: Aerohive HiveAP-330](https://openwrt.org/toh/hwdata/aerohive/aerohive_hiveap-330)
* [FCCID](https://apps.fcc.gov/oetcf/eas/reports/GenericSearchResult.cfm?RequestTimeout=500)
* [Wireless CAT - Aerohive HiveAP 330](https://wikidevi.wi-cat.ru/Aerohive_HiveAP_330)
* [Aerohive HiveAP 330 [ARCHIVED]](http://web.archive.org/web/20160314152617/http://www.aerohive.com/products/access-points/ap330.html)

## PDFs

* [User Guide](PDF/Aerohive-AP330-AP350-UserGuide-Rev1-2102995.pdf)
* [Internal Photos](PDF/Internal-Photos-1498790.pdf)
* [Datasheet 1](PDF/Aerohive-Datasheet-AP330.1.pdf)
* [Datasheet 2](PDF/Aerohive-Datasheet-AP330.2.pdf)
* [Quickstart](PDF/AP330-350-QuickStart-330050-04.pdf)
* [Product Matrix](PDF/Aerohive-Access-Points-Matrix.pdf)
