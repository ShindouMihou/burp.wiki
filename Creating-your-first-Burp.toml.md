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

Most applications tend to have their own configuration, usually in the form of a `.env` file, Burp supports including such configuration using the `environment` properties. It uses a `baseline` (which is the template file, either a `.env.example` or a `.env` file) file, but there are two ways that Burp does this:
1. Client-side (from the development environment)
2. Server-side (from the server to deploy the application)

Generally, when you have an application that requires the deployer to configure the `.env` file in their own development environment, it is recommended to do this via `client-side` which means that **Burp will send the baseline file from the client to the server**.

If you have the `.env` file already configured in some location of the server (and have the location mapped to Burp's container), then you can set `server-side` enabled, or if you want Burp to use environment variables that are on the server (mapped to Burp's container as well) or even that you want Burp to configure it using its own Burpy functions (which we'll get through later), you can have set `server-side` to `true`.

The primary difference between `server-side` and `client-side` is that:
1. Server-side will use the Git repository's baseline file (the file that you configured as the baseline, usually a `.env.example`).
2. Client-side will copy the development environment (where the CLI is used)'s baseline file to the remote server.

When you want to use either one:
1. You want to use `server-side` when you want an automatically generated configuration file (with the help of Burpy functions) and do not need the deployer's configuration.
2. You want to use `client-side` when you want the deployer to configure properties of the configuration file beforehand.

## Functions

```toml
[dependencies.environment]
MONGO_INITDB_ROOT_USERNAME="root"
MONGO_INITDB_ROOT_PASSWORD="[burp: Random(256) AS mongo.password]"

[environment.replacements]
MONGO_URI="mongodb://root:[burp: Use(mongo.password)]@172.17.0.1:2732"
SIGNING_KEY="[burp: Random(256)]"
```

Burp can help you generate hashes, randomized strings, and even do mathematics using its own Burpy functions. You can use these functions by following the syntax:
```
[burp: Function(arguments)]
```

Arguments can also have functions, which can also have functions as their own arguments. Although, when writing a function as an argument, you do not need to include the brackets (`[]`) and instead write them such as:
```
[burp: Function(burp: Function2(arguments2), arguments)]
```

You can also save the result of the function to be used further down the code by adding `AS key` at the end, for example:
```
[burp: Function(arguments)] AS something
```

You can then refer to it using the `Use` function such as in the example:
```
[burp: Use(something)]
```

You can then use these functions to create configuration properties such as in the above example. You can view the list of available functions through the wiki page [`Burpy Functions`](Burpy-Functions).

## Includes

Burp supports transferring files from the development environment to the remote server, this is done through an `includes` property at the top-level (not in `service` nor `dependencies`, but at the top-level). This takes a `source` and a `target` which dictates where it will be stored inside the Burp container.

All included files will be stored at a specific location in the Burp agent container, this is the reason why when deploying Burp, it binds the `$HOME/.burpy/` to `/root/.burpy` which is where it stores files such as temporary build files and included files.

In particular, Burp saves all included files in `.burpy/home/$target`. For example, when you want to include another configuration property such as `git.toml` and you set the target to `data/git.toml` then it will save it under `.burpy/home/data/git.toml`. You can then bind that location to the container using `$HOME/.burpy/home/data/git.toml`.

An example of this is:
```toml
includes = [
    { source = "data/git.toml", target = "data/git.toml" },
    { source = "data/docker.toml", target = "data/docker.toml" },
]
```

In addition, you can also make it so that the included files are required by adding a `required` property such as:
```toml
includes = [
    { source = "data/git.toml", target = "data/git.toml", required = true },
]
```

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

You can spawn third-party services using the `dependencies` property in Burp. Unlike the `service` property, it does not support building them from a Git repository and supports more than one of itself, additionally, it does not support using a `.env` file but rather has to be configured from the TOML file itself.

A dependency must have the following properties for it to be considered proper:
1. `dependencies.name`
2. `dependencies.image`

Make sure that the `dependencies.name` doesn't conflict with other existing containers (Burp prepends `burp.` to avoid non-Burp deployed containers) as Burp will forcibly override the container by default unless you have `dependencies.override` as `false`.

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