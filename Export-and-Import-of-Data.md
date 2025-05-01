# Requirement

For the export and import to work as expected, please make sure you use the same `SALT` environment variable when you import the data

# Export

Data is exported automatically on application startup then on a daily basis afterwards.
The path of the file depends on your setup.

## Default docker setup

If you use the default docker set up without overriding the DB_PATH environment variable, the file will be located in the volume `/config`.

## Overwritten DB_PATH

If the `DB_PATH` you set is just a folder path, the backup should be located within this folder. If the `DB_PATH` you provided is a JDBC url, then the backup file will be next to the app executable, for a Docker setup it mean in `/app/` of the container.

# Import

To import data, make sure you set the environment properties `ALLOW_IMPORT=1` when you run the application.

On application startup, the logs will print an import password, search for `Import password`. Once you have the password you can import your old data with the following curl command:

```shell
curl --request POST \
  --url https://<your instance url>/import \
  --header 'authorization: <importPassword>' \
  --header 'content-type: multipart/form-data' \
  --form file=@<full path to your json exported file>
```

If everything went well you should see the following response:
```json
{
  "timestamp": "May 1, 2025, 2:51:50 PM",
  "status": 200,
  "error": "OK",
  "path": "/import"
}
```

Make sure to remove the `ALLOW_IMPORT` environment variable to prevent new imports of data