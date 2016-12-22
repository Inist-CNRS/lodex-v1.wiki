
# Required options

## baseURL 
base URL for the URIs (by default: http://127.0.0.1:3000)

# Standard options

## access
array of objects containing :
```
login : 
plain: password in plain text
display: real name, as displayed in the application
```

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

URI to connect to mongoDB (by default: mongodb://localhost:27017/lodex)

## port

the port the web application will listen (default: 3000)


