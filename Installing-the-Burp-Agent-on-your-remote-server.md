# Preparing for the installation

Once you have the CLI installed on your server, create a new folder named `burp` and paste the following files onto the folder:
- [`.env.example`](../tree/master/.env.example)
- [`burp.toml`](../tree/master/burp.toml)

Rename the [`.env.example`](../tree/master/.env.example) file into a `.env` then configure.
[`BURP_SECRET`](../tree/master/.env.example#L36) needs to be an argon2id-hashed password. You can convert a text into argon2id by using the `burp hash [text]` command which should hash the text provided in the parameter. Be sure to keep or remember the non-hashed password because you'll need it
during `burp login`.

As for the [`BURP_SIGNATURE`](./tree/master/.env.example#L37), we recommend using something very long and randomized. You can use the CLI to generate one for you
by using the following command:
```
burp eval "[burp: Random(256)]"
```

Make sure to save the signature as well since you'll also need it during `burp login`.

# Installing the agent

Once you have configured everything, you can then run the following command:
```shell
burp here
```

You may be forced to use `sudo` when updating, reinstalling, or similar, especially if Docker uses root since the folder that `burp here` uses will be owned by the root user, 
this can be seen in the visual reference below. Once you've ran the command, it should start building the agent locally before starting the containers in Docker as seen 
in the visual reference below.

Make sure to expose the port of Burp to the public since you'll need to connect to it somehow on the development environment.

<details>
  <summary>Visual Reference</summary>
  
  ![burp-here](https://github.com/ShindouMihou/burp/assets/69381903/e6121a57-982f-49b3-bf2f-b30a28df8d77)
</details>