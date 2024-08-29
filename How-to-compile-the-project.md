See: https://youtu.be/UZX5kH72Yx4
Make sure you have installed all the dependencies with pip and the icons are in the same directory as the python file.
Command:PyInstaller --onefile --noconsole -i WallpaperOS.ico --add-binary "Back.png;." --add-binary "loading.gif;."--add-binary "Lock.png;."--add-binary "Select_Image.png;."--add-binary "tray_icon.png;."--add-binary "tray_icon_light.png;."--add-binary "Unlock.png;."--add-binary "Yesterday.png;." WallpaperOS.py




