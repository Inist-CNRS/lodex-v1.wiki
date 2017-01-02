Configuration options are put in a JSON file.

They can configure Lodex at the start up. With [ezmaster](https://github.com/Inist-CNRS/ezmaster), they can be set for each instance with the config editor.

All options have a default value, but for production some options must be changed.

# Required options

## baseURL
base URL for the URIs (by default: http://127.0.0.1:3000)

# Standard options

## access

If you want restrict access to your Lodex backoffice, add an `access` key containing `login` and `plain` or `sha1` subkeys.

Using `plain` will bypass `sha1` value.

`login` is a username.

`plain` is plain password.

`sha1` is the SHA-1 hash of the password (so that it will not be stored in the settings).

Example for a pwd value of the password:

```json
"access": {
  "login": "user",
  "sha1" : "37fa265330ad83eaa879efb1e2db6380896cf639"
}
```

> *Tip*: to generate a SHA1, either use a Linux commande like `sha1sum` or `shasum` (be careful: don't integrate any carriage return, use `^D` at the end of plain password), or online services like [SHA-1 online](http://www.sha1-online.com/)


## ark
array of objects containing :
```
naan: 12345
subpublisher: XYZ
```

## itemsPerPage

Set how many resources should be displayed in the dataset page. (by default : 20)


## Piwik Code

String contains the piwik code.

# Advanced options

## connectionURI

URI to connect to mongoDB (by default: `mongodb://localhost:27017/lodex`)

## port

The port the web application will listen (default: 3000)


