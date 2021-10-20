Changing a python program to use oauth (really openid connect) authentication instead of cookie-based involves these steps

1. Generate an oauth token. By default, this will update a file called `$HOME/.deriva/globus-credential.json` with the token and some metadata.
2. Get rid of any old-style credentials to make sure they don't get used instead.
3. If you put your oauth token someplace other than $HOME/deriva/globus-credential.json for the user that will be running your program, change the parameters you pass to the deriva CLIs or the deriva-py `get_credential` call.
That's it!

If you decide to revoke your token, you can do that too.

## Generate an oauth token:
```
deriva-globus-auth-utils --host <host> --no-local-server              # for a short-lived token
```
or
```
deriva-globus-auth-utils --host <host> --no-local-server --refresh    # for a long-lived token
```
If you use the `--refresh` option, the generated token will remain valid until you explicitly revoke it.

## Get rid of any old-style credentials
The best way to do this is to log out of any sessions that use those credentials. If that's not practical, you can edit or remove $HOME/credential.json.

## Change the parameters to get_credential, if necessary
If you have a `credential_file=<file>` parameter in your call to `get_credential`, remove it.
If you've put your `globus-credential.json` file somewhere other than it's default location, then you'll need to add the parameter `globus_credential_file=<file>` to your get_credential call. In the end, your call should look like:
```
   cred = get_credential(host)
# or 
   cred = get_credential(host, globus_credential_file='/path/to/your/credential/file`)
```

## Revoking credentials
The easiest way to revoke a credential is to run `deriva-globus-auth-utils` on the server where you created the credential.
```
deriva-globus-auth-utils logout --host <host>       # to log out of one server
# or
deriva-globus-auth-utils logout                     # to log out of all servers
```
```
