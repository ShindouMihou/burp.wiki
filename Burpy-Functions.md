Here are all the available functions that you can use with Burp.

| Name    | Arguments                          | Description                                    |
| ------- | ---------------------------------- | ---------------------------------------------- |
| Concat  | first (string), second (string), ... more strings (optional) | Concatenates two or more strings                |
| Env     | key (string), default (string, optional) | Gets an environment variable                    |
| Hash    | text (string)                       | Hashes a string with argon2id                   |
| Home    | arguments (string)                  | Prepends the home directory to the arguments    |
| Add     | first (number), second (number), ... more numbers (optional) | Adds two or more numbers                        |
| Sub     | first (number), second (number), ... more numbers (optional) | Subtracts two or more numbers                   |
| Div     | first (number), second (number), ... more numbers (optional) | Divides two or more numbers                     |
| Mpy     | first (number), second (number), ... more numbers (optional) | Multiplies two or more numbers                  |
| Mod     | first (number), second (number), ... more numbers (optional) | Uses modulo on two or more numbers              |
| Random  | length (int, max length of 32767)   | Generates a random string with a specific length |
| Store   | key (string), value (string)        | Stores a value to the heap                      |
| Use     | key (string)                        | Gets a value stored in the heap                  |

# Examples
1. `[burp: Concat(hello, ,world, ,universe)]`: `hello world universe` (empty argument means space).
2. `[burp: Env(GOPATH)]`: `$HOME/.go`
3. `[burp: Hash(hello world)]`: `$argon2id$v=19$m=16,t=2,p=1$ZXRzdGVzdGVzdGV0$7E/Ari559oW6qWvyGPBNZQ`
4. `[burp: Add(1,1,2)]`: `4`
5. `[burp: Div(2,2)]`: `1`
6. `[burp: Mpy(2,2,3)]`: `12`
7. `[burp: Mod(2,2)]`: `0`
8. `[burp: Random(16)]`: `CGJvTrl569OrfDxO`
9. `[burp: Store(hello, world)]`: `` (no result for this)
10. `[burp: Use(hello)]`: `world` (based on the previous function)

# Evaluate
You can test all of the functions by using the `eval` command in the command-line tool:
```shell
$ burp eval "[burp: Add(1,1,2)]"
12
```