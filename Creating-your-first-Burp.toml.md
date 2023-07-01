# Knowing the Burp.toml

Burp uses an application-specific configuration file to understand how it will deploy the application, this configuration will include, but is not limited to, the Git repository link of the application, the name of the application, and the build directory of the application. This TOML file will dictate how the application will be deployed and what other dependencies (third-party services) it will also deploy on the remote server.

## Your first application

```toml
[service]
name = "burp"
build = "/"
repository = "https://github.com/ShindouMihou/burp"
```

To have Burp be able to deploy your application, its configuration (`burp.toml`) must have the following properties:
- `service.name`
- `service.build`
- `service.repository`

Read more about the different properties you can configure to the application in: [`Container Properties`](#container-properties).

## Environment Files

```toml
[environment]
baseline = ".env"
override = false
server-side = false
```

The `environment` properties in Burp allow applications to have their own configuration using a `.env` file. This file serves as a template, which can be either a `.env.example` or a `.env` file. Burp provides two ways to handle this configuration:

1. **Client-side**: In this approach, Burp sends the baseline file from the client to the server. It is recommended when the application requires the deployer to configure the `.env` file in their development environment.

2. **Server-side**: If the `.env` file is already configured on the server and mapped to Burp's container, you can enable the `server-side` option. This allows Burp to use the existing file or environment variables on the server for configuration. Alternatively, Burp can also configure the file using its own Burpy functions, which will be discussed later.

The main difference between `server-side` and `client-side` is:

- **Server-side**: Uses the Git repository's baseline file (usually a `.env.example`) for configuration.
- **Client-side**: Copies the baseline file from the development environment (where the CLI is used) to the remote server.

You should choose the appropriate approach based on your requirements:

- Use `server-side` when you prefer an automatically generated configuration file using Burpy functions and do not need the deployer's configuration.
- Use `client-side` when you want the deployer to configure the properties of the configuration file in advance.

## Functions

```toml
[dependencies.environment]
MONGO_INITDB_ROOT_USERNAME="root"
MONGO_INITDB_ROOT_PASSWORD="[burp: Random(256) AS mongo.password]"

[environment.replacements]
MONGO_URI="mongodb://root:[burp: Use(mongo.password)]@172.17.0.1:2732"
SIGNING_KEY="[burp: Random(256)]"
```
Burp provides a variety of Burpy functions that can generate hashes, randomized strings, perform mathematics, and more. You can utilize these functions using the following syntax:

```
[burp: Function(arguments)]
```

Arguments can also include functions, which in turn can have their own arguments. When using a function as an argument, you don't need to include the brackets (`[]`). Here's an example:

```
[burp: Function(burp: Function2(arguments2), arguments)]
```

To store the result of a function for later use, you can add `AS key` at the end, like this:

```
[burp: Function(arguments)] AS something
```

Later on, you can refer to it using the `Use` function. Here's an example:

```
[burp: Use(something)]
```

You can leverage these functions to create configuration properties, as demonstrated in the example above. For a comprehensive list of available functions, you can refer to the `Burpy Functions` wiki page [here](Burpy-Functions).

## Includes

Burp allows the transfer of files from the development environment to the remote server through the `includes` property at the top-level of the configuration (not within `service` or `dependencies`). This property requires a `source` and a `target` parameter to specify the location of the file inside the Burp container.

All included files are stored in a specific location within the Burp agent container. During Burp deployment, it binds `$HOME/.burpy/` to `/root/.burpy`, which is where files like temporary build files and included files are stored.

Specifically, Burp saves all included files in `.burpy/home/$target`. For example, if you want to include a configuration file called `git.toml` and set the target as `data/git.toml`, it will be saved under `.burpy/home/data/git.toml`. You can then bind this location to the container using `$HOME/.burpy/home/data/git.toml`.

Here's an example:

```toml
includes = [
    { source = "data/git.toml", target = "data/git.toml" },
    { source = "data/docker.toml", target = "data/docker.toml" },
]
```

Additionally, you can specify that the included files are required by adding the `required` property:

```toml
includes = [
    { source = "data/git.toml", target = "data/git.toml", required = true },
]
```

This ensures that the specified files must be included, and if any of them are missing, Burp will raise an error.

## Dependencies

```toml
[[dependencies]]
name = "primrose-mongo"
image = "mongo"
ports = [["2732","27017"]]
restart_policy = { name = "always" }
networks = ["mongo"]
volumes = [
    { type = "volume", source = "primrose_data", target = "/data/db" }
]

[dependencies.environment]
MONGO_INITDB_ROOT_USERNAME="root"
MONGO_INITDB_ROOT_PASSWORD="[burp: Random(256) AS mongo.password]"

[[dependencies]]
name = "primrose-cache"
image = "redis"
ports = [["2733","6379"]]
restart_policy = { name = "always" }
```

Burp allows you to spawn third-party services using the `dependencies` property. Unlike the `service` property, `dependencies` does not support building services from a Git repository. It also supports multiple dependencies and does not use a `.env` file for configuration; instead, the configuration needs to be specified directly in the TOML file.

To define a proper dependency, you must include the following properties:

1. `dependencies.name`: This specifies the name of the dependency. It's important to ensure that the name does not conflict with any existing containers. Burp automatically prepends `burp.` to the name to avoid conflicts with non-Burp deployed containers. By default, Burp forcibly overrides the container with the same name unless you explicitly set `dependencies.override` to `false`.

2. `dependencies.image`: This property specifies the image to be used for the dependency. It defines the base image of the third-party service.

Here's an example of a proper dependency definition:

```toml
[dependencies]
name = "my-dependency"
image = "my-dependency-image"
```

In this example, `my-dependency` is the name of the dependency, and `my-dependency-image` is the image to be used.

Please note that additional properties can be included in the `dependencies` section to further configure the service as required by the specific third-party service you are using.

##
### Container Properties

In addition to the two properties, Burp supports the following properties (this works on both `service` and `dependencies`):
1. `hostname` sets the hostname of the container.
2. `user` sets the user of the container (unknown, but it's there), [`Docker documentations`](https://docs.docker.com/engine/reference/commandline/run/#options)
3. `working_directory` sets the working directory inside the container.
4. `command` sets the arguments of the container [`read more`](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile)
5. `entrypoint` sets the entrypoint of the container. [`read more`](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile)
6. `ports` exposes the ports of the container, this is an array of `array of numbers in strings` (e.g. `[["1111","1111"],["2222","2222"]]`)
7. `volumes` sets the volumes of the container, read more about this in [`Container Volumes`](#volumes).
8. `limits` sets the resource limits of the container, read more about this in [`Resource Limits`](#resource-limits).
9. `restart-policy` sets the restart policy of the container, read more about this in [`Restart Policy`](#restart-policy)
10. `networks` sets the networks that this container will be connected to, if it doesn't exist then it will create it. (e.g. `["mongo"]`)
11. `dns` sets the DNS of the container, e.g. `["1.1.1.1"]`)
12. `environment` sets the environment variables of the container, an example seen above.
13. `override` whether to override the container if it already exists.

##
#### Volumes

You can add volumes to a container by adding a `volumes` property, this array accepts items that are of the type:
```go
type ContainerVolume struct {
	Type     string `toml:"type"
	Source   string `toml:"source"
	Target   string `toml:"target"
	ReadOnly bool   `toml:"readonly"
}
```

An example of it would be:
```toml
volumes = [
    { type = "volume", source = "primrose_data", target = "/data/db" }
]
```

There are two supported types of volume binding in Burp:
1. `bind`: binds a host location (the remote server) to a location in the container.
2. `volume` binds a Docker volume to a specific target location in the container.

You can make also set `readonly` to `true` to make the container be able to read the files, but not write to it.

##
#### Resource Limits

Burp supports adding specific resource limits to the container, this can be done by adding a `limits` property with the following structure:
```go
type ContainerResourceLimits struct {
	CPUs       float32?          `toml:"cpus"
	Memory     size?             `toml:"memory"
	SwapMemory size?             `toml:"swap_memory"
}
```

A `size` is either the amount of memory to allocate to the container (in bytes or by writing `[number] Kb`). Meanwhile, `CPUs` dictate how much available CPU resources a container should use. In Docker, this is also called [`cpus`](https://docs.docker.com/config/containers/resource_constraints/#configure-the-default-cfs-scheduler).

An example of this would be:
```toml
limits = { cpus = 1.5, memory = "1 Gb", swap_memory = "1 Gb" }
```

##
#### Restart Policy

Burp also supports a vital policy named `restart policy` which dicates how a container should behave when it crashes, and related. You can set this by adding a `restart_policy` property which accepts a structure such as this:

```go
type ContainerRestartPolicy struct {
	Name              string `toml:"name"
	MaximumRetryCount int    `toml:"maximum_retry_count"
}
```

The `name` refers to the policy being used, this is:
1. `no`: default, do not automatically restart the container. Do not set a `restart policy` if you are using this.
2. `on-failure`: Restarts the container if it exists due to an error, this can also contain a `maximum_retry_count` which indicates how many retries before it stops restarting.
3. `always`: Restarts the container always if it stops, unless it is stopped manually.
4. `unless-stopped`: Similar to `always`, but it is not restarted even after the Docker daemon restarts.

You can read more about this in [`Starting Container Automatically`](https://docs.docker.com/config/containers/start-containers-automatically/)