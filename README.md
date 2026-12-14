# Live Camera plugin for Mini Tokyo 3D

Live Camera plugin displays live cameras along the railroad tracks in the [Mini Tokyo 3D](https://minitokyo3d.com) map, and delivers streaming video.

![Screenshot](https://nagix.github.io/mt3d-plugin-livecam/screenshot1.jpg)

Live Camera plugin is used in [Mini Tokyo 3D Live Demo](https://minitokyo3d.com).

## How to Use

First, load the Mini Tokyo 3D and this plugin within the `<head>` element of the HTML file.

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/mini-tokyo-3d@latest/dist/mini-tokyo-3d.min.css" />
<script src="https://cdn.jsdelivr.net/npm/mini-tokyo-3d@latest/dist/mini-tokyo-3d.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/mt3d-plugin-livecam@latest/dist/mt3d-plugin-livecam.min.js"></script>
```

Then, create a Map instance specifying the `plugins` property, which is the array containing the plugin instance returned by `mt3dLivecam()`.

```html
<div id="map" style="width: 400px; height: 400px;"></div>
<script>
    const map = new mt3d.Map({
        container: 'map',
        plugins: [mt3dLivecam()]
    });
</script>
```

## Options

The plugin accepts the following options.

| Name | Type | Default | Description
| :-- | :-- | :-- | :--
| **`options.url`** | `string` | `'https://mini-tokyo.appspot.com/livecam'` | The URL of the live camera data source. Override this to use your own endpoint instead of the default hosted data.

## How to Build

The latest version of Node.js is required. Move to the root directory of the plugin, run the following commands, then the plugin scripts will be generated in the `dist` directory.
```bash
npm install
npm run build
```

For development, the following command watches the source files and outputs an unminified build with source maps to the `dev` directory. To debug it against Mini Tokyo 3D, set the `MT3D_PLUGIN_LIVECAM` environment variable to the built file (`dev/mt3d-plugin-livecam.js`) and run Mini Tokyo 3D's `npm run dev`, which loads and serves the plugin live on its development page.
```bash
npm run dev
```

## License

Live Camera plugin for Mini Tokyo 3D is available under the [MIT license](https://opensource.org/licenses/MIT).
