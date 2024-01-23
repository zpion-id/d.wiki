# Printer yang didukung
* Local Printers:
  * HP Printer (HPLIP)—– All HP series
  * Canon MP270 series (Canon MP270 series) — All Canon series
  * HP Fax (HPLIP)
* Network Printers:
  * Internet Printing Protocol (http)
  * Internet Printing Protocol (ipps)
  * Internet Printing Protocol (ipp)
  * AppSocket/HP JetDirect
  * Internet Printing Protocol (https)
  * LPD/LPR Host or Printer
  * Windows Printer via SAMBA

# Package yang dibutuhkan
* cups
* cups-client

Install jika belum ada
```
sudo apt-get install cups cups-client "foomatic-db"
```

# Menambahkan user ke Group lpadmin
```
adduser root lpadmin
```
atau
```
adduser nama-user lpadmin
```

cek apakah user sudah masuk ke group lpadmin

```
groups root
```
atau
```
groups nama-user
```

# Restart cups
```
sudo service cups restart
```


# Konfigurasi cups
sebelum konfogurasi cups.
cek apakah printer sudah ke deteksi di port usb :
```
lsusb
```

Jika belum ada, cek file <code>/etc/cups/cups-files.conf</code> apakh user sudah ditambahkan jika belum lakukan berikut ini 
```
usermod -a -G lpadmin nama-user
```

Jika sudah ada buka browser dan menuju ke http://127.0.0.1:631/

* **CUPS for Administrators — Adding Printers and Classes — Add
printer.**
* Masukan  username(system account) dan password(system password)
* Pilih printer

# Menambahkan service cups pada autostart
* Setting -> session and Startup -> Applicaion Autostart
* Klik tombol Add
* Isi dengan
  * Name: Cups & printers
  * command : <code>service cups start</code>
  * comment: CUPS-standards-based, open source printing system

# sumber
https://subba-lakshmi.medium.com/how-to-install-and-configure-printers-on-kali-linux-78a0476b3cfe
