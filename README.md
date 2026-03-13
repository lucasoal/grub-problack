<div align="center">
	<picture>
	<source media="(prefers-color-scheme: dark)" srcset="assets/background/FHD/ProBlack.png">
	<source media="(prefers-color-scheme: dark)" srcset="assets/background/FHD/ProBlack.png">
		<img src="assets/background/FHD/ProBlack.png" width="500">
	<!-- <br><br><br> -->
	<!-- <hr> -->
<h1>Minimalist ProBlack Edition</h1>

<img src="https://img.shields.io/badge/Author-lucasoal-blue?logo=github&logoColor=white"> <img src="https://img.shields.io/badge/License-MIT-750014.svg">
<br>
<img src="https://img.shields.io/badge/Version-1.0.0-white"> <img src="https://img.shields.io/badge/Target-GRUB2-001.svg?logo=gnubash&logoColor=white"> <img src="https://img.shields.io/badge/Style-BigSur-black.svg?logo=apple&logoColor=white"> 
<br>
<img src="https://img.shields.io/badge/Resolution-1920x1080-white">
</div>

## What is it?
**Minimalist ProBlack** is Clean BigSur-inspired GRUB2 theme with SF Pro typography. 

- Optimized for `1920x1080` (FHD) screens.

## Installation
The source code is hosted on GitHub at: https://github.com/lucasoal/grub-problack

> [!IMPORTANT]
> Ensure your GRUB is configured to support the theme's resolution (1920x1080) for the best visual results.

- **Automated Copy**
	```bash
	# Create directory and copy assets
	sudo mkdir -p /boot/grub/themes/problack
	sudo cp -r . /boot/grub/themes/problack/
	```
- **System Activation**
	```bash
	# Edit /etc/default/grub and set:
	GRUB_THEME="/boot/grub/themes/problack/theme.txt"
	GRUB_GFXMODE="1920x1080"
	
	# Finally, update GRUB
	sudo update-grub
	```

## License
- [MIT](https://github.com/lucasoal/grub-problack/blob/main/LICENSE)

## Dependencies
- [GRUB2](https://www.gnu.org/software/grub/) | [SF Pro Font Family](https://developer.apple.com/fonts/)

<hr>

[⇧ Go to Top](#table-of-contents)