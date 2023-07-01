# Adding the remote server

Once you have the CLI installed on your development environment, and have the Agent installed on the server, you can save the credentials locally (with encryption) 
using the Burp CLI by running the following command:
```shell
burp login
```

It should prompt you for information such as `encryption key`, `server name`, `server address`, `secret token` and `signature`, you should fill it up and remember to always 
have a memory of what the encryption key and server name is, as both will be needed for Burp to fetch the credentials later on. The `secret` and `signature` should've been 
what you've set on the server, but this time, the `secret` should not be hashed.

To ensure that communications between the agent and the cli are encrypted, HTTPS is required. If you do not have an SSL certificate, then Burp should automatically generate 
its own self-signed certificates. Remember to add `https://` to your `server address` though, otherwise the CLI will reject.

Once you've filled everything, you should be ready to go.

# Removing the remote server
You can also remove an existing server from the command-line tool by using the following command:
```shell
burp logout [server_name]
```