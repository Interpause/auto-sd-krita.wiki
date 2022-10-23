If you can solve any of these, feel free to make a pull request.

## Maintenance

- Regularly update to upstream & fix resultant bugs.
  - I will do this at least once a week; more often if there are no breaking changes.
- Improve & document the API.
- _Proper_ Docker support and integration with Devcontainers.

## Upstream

- Figure out API for calling scripts.
  - Mainly to add back SD upscaling, it was refactored to a script upstream. See <https://github.com/AUTOMATIC1111/stable-diffusion-webui/commit/91bfc71261e160451e89f35a7c0eef66ff98877c>.
  - Add Outpainting MK2 script.
- Hypernetwork selection.
- Fix new samplers that need configuration.
- Expose sampler parameters with explanation.
- Expose more config options present in `krita_config.yaml` in the GUI.
  - Seed variation
  - scripts

## Features

- Outpainting, of which possibilities are:
  - Dedicated outpainting tab
  - Using Sketch + Inpaint as Outpaint technique
  - Figure out script API/copy the mechanism of outpainting MK2
- Save prompts used per Krita document.
- Make it more convenient to send images to/from webUI.
- More user feedback.
  - Figure out APIs for live progress feedback.
  - API to feedback token limit.
- Use alpha channel instead of white channel for masking
  - The pipeline actually treats the luminance mask as alpha during blending. take advantage of this for finer blending control
  - investigate using the scribbled corrections itself as the mask instead of needing a separate inpaint layer

## Bugs

- Figure out how to do async with pyQt to prevent GUI freeze.

## Unrelated

- Hmmm tag auto-complete... How would I do that in PyQt? https://github.com/DominikDoom/a1111-sd-webui-tagcomplete