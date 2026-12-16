# Pauliceia: geoserver-rest

Service of the Pauliceia 2.0 platform that publishes, lists and removes layers in GeoServer on behalf of [vgiws](https://github.com/pauliceia/vgiws).

When a user creates a layer on the platform, vgiws saves the data as a new table in PostGIS and asks this service to publish it in GeoServer, which then serves the layer to the front end. When the layer is deleted, vgiws asks this service to remove it.

```
front end ──> vgiws ──> geoserver-rest ──> GeoServer ──> PostGIS
```

It is a small Node.js API (Express) that translates simple JSON requests into calls to the [GeoServer REST API](https://docs.geoserver.org/main/en/user/rest/index.html), so vgiws does not need the GeoServer administrator credentials:

| Request | What it does |
| :---- | :---- |
| `GET /` | returns the status of the service |
| `GET /layers/<workspace>/<datastore>` | lists the layers published from a datastore |
| `POST /layer/publish` | publishes a table as a layer (`workspace`, `datastore`, `layer`, `description`, `projection`) |
| `DELETE /layer/remove/<workspace>/<datastore>/<layer>` | removes a layer |

## How to contribute

Thank you for your interest in contributing to Pauliceia 2.0. Before opening an issue or a pull request, read the guidelines in [CONTRIBUTING.md](https://github.com/pauliceia/issues/blob/master/CONTRIBUTING.md).

## How to run

Follow the README of [pdc](https://github.com/pauliceia/pdc), which sets up the whole platform and runs this repository in the container `pauliceia_geoserver_rest`. The service answers at `http://localhost:3005`:

```sh
curl http://localhost:3005/
```

The configuration comes from environment variables, set in pdc in `env_files/geoserver_rest.env`. The main ones are `URL_GEOSERVER` (in pdc, `http://pauliceia-geoserver:8080/geoserver`), `USER_GEOSERVER` and `PASS_GEOSERVER`, which must match the GeoServer credentials. The others are listed in `_config/environment-test.js`.

The routes do not require a token (the policy in `policies/auth.js` is not applied to them), so keep the service reachable only inside the Docker network.

## Documentation

The routes are documented in [`routes/doc`](routes/doc), with parameters, examples and errors.

## Troubleshooting

**The container stops right after starting, with `Cannot find module`.** If the missing module is `_config/environment`, create it from the model: `cp _config/environment-test.js _config/environment.js`. The file is kept out of Git because, on the servers, it holds the real configuration; locally, the model works as it is (the setup of pdc creates it). If another module is missing, the dependencies were not installed: they must be installed with `npm install --before=2018-09-28`, because the current versions do not run on the Node of the image (see pdc).

**`ERRO: connection with geoserver` or `workspace or datastore not found`.** The service cannot reach GeoServer, or the workspace, datastore or password is wrong. Check `URL_GEOSERVER` and `PASS_GEOSERVER`, and that the workspace `pauliceia` and the datastore exist in GeoServer.

**`Resource named '<layer>' already exists in namespace: 'pauliceia'`.** There is already a layer with that name in the workspace. On the platform, the name of the layer comes from the name typed when it is created: choose another one.

## Pauliceia 2.0

Pauliceia 2.0 is an open source, collaborative web platform to map the history of São Paulo between 1870 and 1940. It is developed by the [Hímaco group](https://himaco.unifesp.br) (História, Mapas e Computadores, UNIFESP), and this service was originally created by researchers of INPE (Instituto Nacional de Pesquisas Espaciais).

## License

This work is licensed under a [Creative Commons Attribution 3.0 Unported License](https://creativecommons.org/licenses/by/3.0/).
