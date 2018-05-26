JWTReader es muy simple de usar, la libreria contiene 4 clases que hacen todo el trabajo

```
   String ACCESS_TOKEN = "hHgKBIU8GUB7B292H7BJJlBSLSSHHBJbIN08h7b87FyF75D45V8V0GUYGUBVVjjq";
   JWT jwt = new JWT( ACCESS_TOKEN ) ;
   jwt.getHeader(); //obtenemos la cabecera del token
   jwt.getPayload(); //obtenemos el payload del token
   jwt.getToken(); //obtenemos el access token pasado como parametro en el constructor
```