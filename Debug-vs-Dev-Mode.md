There are two configurations available: `DEBUG` and `DEV_MODE`.

## Debug

If you enable `DEBUG`, the `debug.log` file will be available and the container will always compile which mean the compiled services will not be saved into the state.

## Developer mode

The developer mode is for assets building. When you enable it, the Vite dev server will be used to serve assets instead of using the bundled assets.