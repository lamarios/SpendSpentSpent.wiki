
# Import

To import data, make sure you set the environment properties `ALLOW_IMPORT=1` when you run the application.

On application startup, the logs will print an import password, search for `Import password`. Once you have the password you can import your old data with the following curl command:

```shell
curl --request POST \
  --url https://sss.ftpix.com/import \
  --header 'authorization: <importPassword>' \
  --header 'content-type: multipart/form-data' \
  --form file=@<path to your json exported file>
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