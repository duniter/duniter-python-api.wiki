At the time of writing (October 2016), Duniter clients ask only for your credentials.

It is a couple of two secret strings:

* The Pass Phrase (aka Salt)
* The password

This kind of access to your wallet is called "Brain Wallet", because it is saved in your brain.
Nobody can steal them, cause you keep them only in your memory !

But what happened if you loose your memory ?
If you forget your credentials ?

You're f***ed ! You have no way to access your Duniter account anymore...

Thankfully, Duniter clients will soon support the use of your secret key to access your account.

With your credentials, you can generate private key strings and save them in a safe and secure place.

On a hard drive, a dvd, a CD or printed on paper !

It is called a "Hard Wallet", cause the keys exists on a physical object.

This is a tutorial to generate and save your private keys as json format for future use:

```python
from duniterpy.key import SigningKey

# CONFIG #######################################

# Credentials should be prompted or kept in a separate secure file
# create a file with the salt on the first line and the password on the second line
# the script will load them from the file
CREDENTIALS_FILE_PATH = "/home/username/credentials.txt"

# WARNING : Hide this file in a safe and secure place
# If one day you forget your credentials,
# you'll have to use one of your private keys instead
PRIVATE_KEYS_FILE_PATH = "/home/username/duniter_account_private_keys.txt"

################################################

# load credentials from a text file
salt, password = open(CREDENTIALS_FILE_PATH).readlines()[:2]

# save keys in a file in json format
SigningKey(salt, password).save(PRIVATE_KEYS_FILE_PATH)

# document saved
print("Private keys saved in %s" % CREDENTIALS_FILE_PATH)
```


