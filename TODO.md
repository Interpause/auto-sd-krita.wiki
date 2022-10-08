# TODO

1. Regularly update to upstream & fix resultant bugs.
    - I will do this at least once a week; more often if there are no breaking changes.
2. Figure out API for calling scripts.
    - Mainly to add back SD upscaling, it was refactored to a script upstream. See <https://github.com/AUTOMATIC1111/stable-diffusion-webui/commit/91bfc71261e160451e89f35a7c0eef66ff98877c>.
3. Fix remote usage of the Krita plugin.
4. Expose config options present in `krita_config.yaml` in the GUI.
    - Including using scripts.
5. Improve & document the API.
6. _Proper_ Docker support and integration with Devcontainers.
7. Figure out how to do async with pyQt to prevent GUI freeze & allow progress feedback
8. Expose sampler parameters with explanation.