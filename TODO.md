If you can solve any of these, feel free to make a pull request.

- Regularly update to upstream & fix resultant bugs.
  - I will do this at least once a week; more often if there are no breaking changes.
- Figure out API for calling scripts.
  - Mainly to add back SD upscaling, it was refactored to a script upstream. See <https://github.com/AUTOMATIC1111/stable-diffusion-webui/commit/91bfc71261e160451e89f35a7c0eef66ff98877c>.
  - Add Outpainting MK2 script.
- Fix remote usage of the Krita plugin.
- Save prompts used per Krita document.
- Fix new samplers that need configuration.
- Expose more config options present in `krita_config.yaml` in the GUI.
  - Seed variation
  - scripts
- Figure out how to do async with pyQt to prevent GUI freeze.
- More user feedback.
  - Figure out APIs for live progress feedback.
  - API to feedback token limit.
- Expose sampler parameters with explanation.
- Improve & document the API.
- _Proper_ Docker support and integration with Devcontainers.