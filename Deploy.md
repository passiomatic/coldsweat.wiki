There are several ways to deploy Coldsweat on a "production" server.


## Deploy using Gunicorn and Nginx
* See [[Using Coldsweat with Nginx]]
* See [[Using Coldsweat with Gunicorn and Nginx]]

## Deploy using Passenger
See [[Deploy on DreamHost]]

## Offloading static assets

When using the default development web server, Coldsweat serves all static assets needed to run the web UI: CSS styles, JavaScript code, and images. This is convenient while writing software because developer keeps changing these file and she wants to see the changes to happen immediately.

However, when you deploy Coldsweat you want those assets to be loaded from the web server of choice, which is more efficient in serving static files. To do that Coldsweat integrates [[Flask CDN|https://github.com/paylogic/flask-cdn]] extension which lets you specify a different URL as "base path" for all assets.

This is done via the `FLASK_CDN_DOMAIN` environment variable: 

```
export FLASK_CDN_DOMAIN="cdn.example.com"
```

Or by adding `CDN_DOMAIN` to Coldsweat `config.toml` file:

```
# ...Other settings
CDN_DOMAIN="cdn.example.com"
```

See [[Static Asset URLs|https://github.com/paylogic/flask-cdn#static-asset-urls]] for more information.
