# **Here is the usage of my tool crypt_manager**

To get a general help message on the usage, type:

`python3 crypt_manager.py --help`

First you need to generate a key that you can use for encryption and decrypton:

`python3 crypt_manager.py generate --output key.txt`

Then you can use this key to encrypt a message of your choice:

`python3 crypt_manager.py encrypt --message 'this is your very secret message' --keyfile key.txt`

the output will look like following and is your encrypted message:
`'aKbqMbqMz?MqN&jNaMzNqq>*N'`

Now you can decrypt this message with the same key:

`python3 crypt_manager.py decrypt --message 'aKbqMbqMz?MqN&jNaMzNqq>*N' --keyfile key.txt`

If your output is the decrypted message - Congratulations!
