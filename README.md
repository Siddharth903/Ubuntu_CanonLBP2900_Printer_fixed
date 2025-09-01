# Ubuntu_CanonLBP2900_Printer_fixed
Correct Printer Back-end and install these files for Ubuntu 24.04 LTS

# 🖨️ Canon LBP2900 Printer Fix Guide (Ubuntu/Linux)

## 1. Install Dependencies


sudo apt update
sudo apt install build-essential libglade2-dev libcups2-dev cups system-config-printer




## 2. Download & Install Canon CAPT Driver

1. Download CAPT driver (from Canon Asia/Europe site).
   File usually named like: `Linux_CAPT_PrinterDriver_Vxxx_uk_EN.tar.gz`

2. Extract and install:


tar -xvzf Linux_CAPT_PrinterDriver_Vxxx_uk_EN.tar.gz
cd Linux_CAPT_PrinterDriver_Vxxx_uk_EN
cd 64-bit_Driver  # or 32-bit_Driver depending on your system
sudo dpkg -i cndrvcups-common_*.deb
sudo dpkg -i cndrvcups-capt_*.deb


Fix missing dependencies if any:


sudo apt --fix-broken install




## 3. Add Printer to CUPS

Find USB ID:


lsusb


Example output (for LBP2900):


Bus 001 Device 005: ID 04a9:2676 Canon, Inc. LBP2900


Add printer:


sudo lpadmin -p LBP2900 -m CNCUPSLBP2900CAPTK.ppd -v ccp://localhost:59687 -E




## 4. Start & Enable Canon Daemon (CCPD)


sudo systemctl stop ccpd
sudo systemctl disable ccpd

sudo cp /etc/init.d/ccpd /etc/systemd/system/ccpd.service
sudo systemctl daemon-reload
sudo systemctl enable ccpd
sudo systemctl start ccpd


Check status:


systemctl status ccpd


Should show **active (running)**.



## 5. Register Printer with CCPD


sudo ccpdadmin -p LBP2900 -o /dev/usb/lp0


Verify:


ccpdadmin


You should see `LBP2900` mapped.



## 6. Restart Services & Test Print


sudo systemctl restart cups
sudo systemctl restart ccpd


Print test page from:


system-config-printer


(or Ubuntu Printer Settings → LBP2900 → Test Page).



## 7. Common Debug Fixes

* If printer not detected:


lsusb
dmesg | grep -i usb


* If daemon not running:


sudo systemctl restart ccpd


* If nothing prints:


sudo cancel -a


(restart print queue)
