## Start
* To start the docker container of `fuse-tool-cellfie`, run the following command in the root dir:
```
./up.sh
```
  * This would launch the tool at `http://localhost:{API_PORT}/docs`.

* To validate that the container has launched successfully, run the following command to launch `fuse-tool-cellfie` docs on `localhost`:

  ```
  curl -X 'GET' 'http://localhost:${API_PORT}/docs' -H 'accept: application/json' | jq -r 2> /dev/null
  ```

The `{API_PORT}` variable should be replaced with the value assigned in `.env` config file.

## Stop
To bring down the container, run the following command in the root dir:

```
./down.sh
```