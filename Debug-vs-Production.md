There are two configurations available: `DEBUG` and `PRODUCTION`.

## Debug

If you enable `DEBUG`, the `debug.log` file will be available and the container will always compile which mean the compiled services will not be saved into the state.

## Production mode

The production mode is for assets building. When you disable it, the Vite dev server will be used to serve assets instead of using the bundled assets.