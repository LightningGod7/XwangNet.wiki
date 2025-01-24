

```shell
git clone https://github.com/vrnetlab/vrnetlab.git
sudo apt install python3-lxml
cd openwrt
make download
make build
```
Experiencing Download error
```
bob@bob:~/Desktop/vrnetlab/openwrt$ make build
python3 download.py
/home/bob/Desktop/vrnetlab/openwrt/download.py:30: SyntaxWarning: invalid escape sequence '\d'
  if not re.match('^\d{2}\.\d{2}\.\d+', rel):
Downloaded openwrt-18.06.9-x86-64-combined-ext4.img.gz (6681358 bytes)
Downloaded openwrt-19.07.9-x86-64-combined-ext4.img.gz (8184230 bytes)
Downloaded openwrt-21.02.7-x86-64-generic-ext4-combined.img.gz (10458802 bytes)
Downloaded openwrt-22.03.7-x86-64-generic-ext4-combined.img.gz (11366745 bytes)
Downloaded openwrt-23.05.5-x86-64-generic-ext4-combined.img.gz (11352149 bytes)
Downloaded openwrt-24.10.0-rc6-x86-64-generic-ext4-combined.img.gz (11962248 bytes)
for F in `ls *.img.gz`; do gunzip -f $F; done

gzip: openwrt-21.02.7-x86-64-generic-ext4-combined.img.gz: decompression OK, trailing garbage ignored

gzip: openwrt-22.03.7-x86-64-generic-ext4-combined.img.gz: decompression OK, trailing garbage ignored

gzip: openwrt-23.05.5-x86-64-generic-ext4-combined.img.gz: decompression OK, trailing garbage ignored

gzip: openwrt-24.10.0-rc6-x86-64-generic-ext4-combined.img.gz: decompression OK, trailing garbage ignored
make: *** [Makefile:18: download] Error 2
```