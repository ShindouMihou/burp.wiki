![Demo](https://user-images.githubusercontent.com/69381903/248496743-4740b2a8-1720-434e-b624-fa55f307e6f4.gif)
# Deploying your first application

Once you have completed all that is needed, from creating the `burp.toml`, configuring what needs to be configured, and installing the Burp agent on the server (plus the CLI on the client-side), then you are ready to deploy the application.

You can deploy the application by running:
```shell
burp deploy
```

## Other commands

Burp also supports the following commands:
- `restart`: restarts the containers specified under the `burp.toml`.
- `start`: starts the containers specified under the `burp.toml`, unlike `deploy`, this doesn't spawn new containers.
- `stop`: stops the containers specified under the `burp.toml`
- `remove`: removes all the containers specified under the `burp.toml`

You can also deploy an application locally by using the `here` command which temporarily allows the CLI to act as a Burp agent to handle the deployment:
```
burp here
```