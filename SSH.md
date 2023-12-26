## Generate Keys in the Command Line (Windows)
1. Open CMD.
1. Type `ssh-keygen` and hit Enter.
1. You'll be prompted to give your key a name and save it in a specific location.
1. If you use the defaults then it will save your keys in `C:\User[YourUserName].ssh`
1. Next, you'll be asked to enter a passphrase. If you don't want a passphrase then just hit Enter.
1. The key will be generated inside.

## Add SSH Keys to Your GitHub Account
1. Log into your GitHub account.
1. Click your avatar and choose Settings
1. Select SSH and GPG keys
1. Click New SSH key
1. Enter a title in the field
1. Paste your public key into the Key field
1. Click Add SSH key

## Integrate an already generated SSH key to git bash
1. The private key is in `C:\User[YourUserName].ssh` folder.
1. Find the `ssh_config` file in `C:\Program Files\Git\etc\ssh`
1. Add a new line to `ssh_config` referring to the location of the private key and save it. (admin elevated account needed)

![image](https://github.com/mamunreza/how-to/assets/9191916/74c86a4f-85e6-4059-b796-9b2ba7505b83)


Ref: [Connecting to GitHub with SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)
