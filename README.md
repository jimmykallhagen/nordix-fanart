# Nordix Fanart/Wallpaper

- [**GNU Shared Its Power And Linux Was Born**](GNU-Linux)
- [**The Forbidden Power - ZFS**](the-forbidden-power-ZFS)
- [**Tux The Puppet Master**](Tux-the-puppet-master)

---

## License guide for media

**Install perl-image-exiftool.**

Arch Linux:
```bash
sudo pacman -S perl-image-exiftool
```
---

### License: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

The recommended license for artwork in this project.

- **Share** – copy and redistribute in any medium or format
- **Adapt** – remix, transform, or build upon the material
- **Use commercially**

**Terms:**

- **Attribution** – give appropriate credit to the author
- **ShareAlike** – derivatives must be distributed under the same license (CC BY-SA 4.0)   

### **How to set your license**

Write metadata to a single image:
```bash
exiftool -r \
-XMP-dc:creator="Jimmy Källhagen" \
-XMP-dc:rights="© 2026 Jimmy Källhagen" \
-XMP-xmpRights:Marked=True \
-XMP-xmpRights:UsageTerms="CC BY-SA 4.0" \
-XMP-cc:License="https://creativecommons.org/licenses/by-sa/4.0/" \   
-XMP-dc:description="Nordix fanart Linux wallpaper" \
"/path/to/your/image-folder/image.png"
```

Batch write:
```bash
exiftool -r \
-XMP-dc:creator="Jimmy Källhagen" \
-XMP-dc:rights="© 2026 Jimmy Källhagen" \
-XMP-xmpRights:Marked=True \
-XMP-xmpRights:UsageTerms="CC BY-SA 4.0" \
-XMP-cc:License="https://creativecommons.org/licenses/by-sa/4.0/" \   
-XMP-dc:description="Nordix fanart Linux wallpaper" \
"/path/to/your/image-folder/"
```

**Overwrite existing metadata - without create a backup file**

Write metadata to a single image:
```bash
exiftool -r -overwrite_original \
-XMP-dc:creator="Jimmy Källhagen" \
-XMP-dc:rights="© 2026 Jimmy Källhagen" \
-XMP-xmpRights:Marked=True \
-XMP-xmpRights:UsageTerms="CC BY-SA 4.0" \
-XMP-cc:License="https://creativecommons.org/licenses/by-sa/4.0/" \   
-XMP-dc:description="Nordix fanart Linux wallpaper" \
"/path/to/your/image-folder/image.png"
```

Batch write:
```bash
exiftool -r -overwrite_original \
-XMP-dc:creator="Jimmy Källhagen" \
-XMP-dc:rights="© 2026 Jimmy Källhagen" \
-XMP-xmpRights:Marked=True \
-XMP-xmpRights:UsageTerms="CC BY-SA 4.0" \
-XMP-cc:License="https://creativecommons.org/licenses/by-sa/4.0/" \   
-XMP-dc:description="Nordix fanart Linux wallpaper" \
"/path/to/your/image-folder/"
```

- Change the info to your own.
- pick the license you want to use

---

###  **Show metadata**

**IPTC and XMP format**
```bash
exiftool -a -G1 -s "image.png"
```

**Extract XMP as text file**
```bash
exiftool -b -XMP "image.png" > "image.xmp"
```

---
![The-forbidden-power](https://github.com/jimmykallhagen/nordix-fanart/blob/main/the-forbidden-power-ZFS/the-forbidden-power-4k.png)
![THe-puppetmaster-hand](https://github.com/jimmykallhagen/nordix-fanart/blob/main/Tux-the-puppet-master/puppet-master-windows.png)
![GNU-shard-his-powrer-enhaced](https://github.com/jimmykallhagen/nordix-fanart/blob/main/GNU-Linux/Nordix-GNU-shared-its-power-and-Linux-was-born-4k.png)
![GNU-shard-his-powrer-enhaced](https://github.com/jimmykallhagen/nordix-fanart/blob/main/GNU-Linux/Nordi-shader-enhanced-GNU-shared-its-power-and-Linux-was-born-4k.png)
