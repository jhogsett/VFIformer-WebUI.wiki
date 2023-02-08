## App configuration is set via `config.yaml`

### Notable settings

- model (parameter passed to VFIformer)
  - path to the VFIformer downloaded model
- gpu_ids (parameter passed to VFIformer)
  - should be "0" to use the local GPU and "-1" for CPU
  - I tried and was unable to run VFIformer without the GPU
- auto_launch_browser
  - True to open the app in a browser tab
- server_port
  - local port to use for Web UI access
  - default is `7862` rather than the usual Gradio default of `7860` to avoid conflicting with other Gradio apps
- server_name
  - server address to use for Gradio http server
  - default is "0.0.0.0" which makes the app available on the local network as well
  - to prevent this, set to "127.0.0.1" or None
- interpolate_settings\[gif_duration\]
  - total time in ms for the animated GIF preview
  - default is 3000

### All Settings

```YAML
directories:
  working: "./temp"
  output_interpolation: "./output/interpolation"
  output_inflation: "./output/inflation"
  output_search: "./output/search"
model: "./pretrained_models/pretrained_VFIformer/net_220.pth"
gpu_ids: "0"
auto_launch_browser: True
server_port: 7862
server_name: "0.0.0.0"
interpolate_settings:
  gif_duration: 3000
  create_gif: True
  create_zip: True
  create_txt: True
user_interface:
  theme: "default"
  css_file: "webui.css"
```