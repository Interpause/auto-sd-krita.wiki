Mostly the same as <https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki>. However, to increase clarity, I appended `.template` to `webui-user.bat` and `webui.sh`. Copy, rename and fill in their values before proceeding per normal.

Then, follow from [Plugin Installation](#plugin-installation) onwards. Small tip, use symlinks if you want the plugin to auto-update:

```sh
# symlink on windows
mklink /j C:\\...\pykrita\krita_diff C:\\...\auto-sd-krita\krita_plugin\krita_diff
mklink C:\\...\pykrita\krita_diff.desktop C:\\...\auto-sd-krita\krita_plugin\krita_diff.desktop

# symlink on linux
ln -rs /.../auto-sd-krita/krita_plugin/krita_diff /.../pykrita/krita_diff
ln -rs /.../auto-sd-krita/krita_plugin/krita_diff.desktop /.../pykrita/krita_diff.desktop
```