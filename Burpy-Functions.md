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
