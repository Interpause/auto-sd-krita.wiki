This guide assumes you have [AUTOMATIC1111/stable-diffusion-webui](https://github.com/AUTOMATIC1111/stable-diffusion-webui) installed. The below commands will allow you to try out `auto-sd-krita` on your **existing installation** and switch back once you are done.

```sh
git remote add krita https://github.com/Interpause/auto-sd-krita.git
git fetch krita
git switch --detach krita/master
```

To revert:
```sh
git switch master
```

## Next Steps

Continue on from [Install Guide#Plugin Installation](https://github.com/Interpause/auto-sd-krita/wiki/Install-Guide#plugin-installation).