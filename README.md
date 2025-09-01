# Ubuntu_CanonLBP2900_Printer_fixed
Correct Printer Back-end and install these files for Ubuntu 24.04 LTS

# First download the deb files and setup.sh and Perform
  open terminal and type- $./canon_lbp_setup.sh
  Always connect your Printer either USB or Bluetooth and connect reconnect select your Printer as there would be a all list of printer present 
  Mostly it will work correctly if not proceed by below steps.

## Canon LBP2900 on Ubuntu (24.04 and similar) using the steps we debugged together.
   This will make your printer work on boot and after unplug/replug without manual intervention.



# 🖨️ Canon LBP2900 Ubuntu Installation & Auto-Fix Guide

## 1. Install Canon CAPT Driver

1. Download & install the CAPT driver (v2.71). If you don’t have it already:

   
   sudo apt update
   sudo apt install libglade2-0
   # Then install the Canon CAPT deb package you downloaded (cnrdrvcups-capt & cnrdrvcups-common)
   sudo dpkg -i cnrdrvcups-common*.deb cnrdrvcups-capt*.deb
   sudo apt --fix-broken install
   

2. Restart CUPS:

   
   sudo service cups restart
   



## 2. Add the Printer

1. Find device path:

   
   lpinfo -v | grep LBP2900
   

   You’ll see something like:

   
   direct usb://Canon/LBP2900?serial=0000A2B9AL3J
   

2. Register printer with CUPS:

   
   sudo lpadmin -p LBP2900 -m CNCUPSLBP2900CAPTK.ppd -v ccp:/var/ccpd/fifo0 -E
   

3. Map printer in CCPD:

   
   sudo /usr/sbin/ccpdadmin -p LBP2900 -o /dev/usb/lp0
   

4. Verify:

   
   sudo /usr/sbin/ccpdadmin -l
   

   Expected:

   
   LBP2900 -> /dev/usb/lp0
   



## 3. Fix `ccpd.service`

1. Edit service file:

   
   sudo nano /etc/systemd/system/ccpd.service
   

2. Paste:

   ini
   [Unit]
   Description=Canon Printer Daemon for CUPS
   After=cups.service
   Requires=cups.service

   [Service]
   ExecStart=/usr/sbin/ccpd
   ExecStop=/usr/bin/pkill -f ccpd
   Restart=always
   RestartSec=5
   Type=forking

   [Install]
   WantedBy=multi-user.target
   

3. Reload and enable:

   
   sudo systemctl daemon-reload
   sudo systemctl enable ccpd
   sudo systemctl restart ccpd
   

4. Verify it runs:

   
   ps -e | grep ccpd
   

   ✅ You should see two ccpd processes.



## 4. Auto-Restart When Printer is Plugged

1. Create a udev rule:

   
   sudo nano /etc/udev/rules.d/85-canon-lbp2900.rules
   

2. Paste:

   
   SUBSYSTEM=="usb", ATTRS{idVendor}=="04a9", ATTRS{idProduct}=="2676", ACTION=="add", RUN+="/bin/systemctl restart ccpd.service"
   

3. Reload rules:

   
   sudo udevadm control --reload-rules
   

Now whenever you plug in the printer, `ccpd` restarts automatically.



## 5. Test Printing

1. Test via CLI:

   
   echo "Hello Canon" | lp -d LBP2900
   

2. Or GUI:
   Settings → Printers → LBP2900 → Test Page



# 🎯 Final Behavior

* ✅ On boot: Printer is ready automatically.
* ✅ If unplug/replug: udev rule restarts CCPD automatically.
* ✅ No need to redo steps again.

