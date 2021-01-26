If you want to access box file with a local instance of R, the boxR library does a good job of handling the oauth dance.  However, if you are running on a remote machine, you will not be able to perform the oauth dance.  Here is a workaround...

1. Perform the oauth dance locally:

```
library(boxr)
box_auth(client_id = xxx,client_secret = yyy ) # where xxxx = your client id and yyyy = your client secret
```

   * You can just use box_auth() if you create a file .Renviron containing
```    
       BOX_CLIENT_ID= xxxx  
       BOX_CLIENT_SECRET= yyyy 
```

If your bearer token has expired, boxr will open a browser to get a new token.

2. Look in your home directory.  A file named .boxr-oauth was created.
3. Copy .boxr-oauth to the home directory of your remote machine.
4. Start R and authenticate with the bearer token from you localhost
```
library(boxr)
box_auth()
```
**Note**: if you don't have an .Renviron file on the remote machine either copy your local .Renviron file or supply a client_id and client_secret.

