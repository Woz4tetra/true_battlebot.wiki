# Generate SSH keys

- Generate identifier keys: `ssh-keygen`. No passphrase. Default file directory.

```
Generating public/private rsa key pair.
Enter file in which to save the key (~/.ssh/id_rsa):
Enter passphrase (empty for no passphrase):
The key fingerprint is:
SHA256:?? ??@??
The key's randomart image is:
??
```
- Install openssh server: `sudo apt-get install openssh-server`
- Copy to authorized keys: `cp ~/.ssh/id_rsa.pub ~/.ssh/authorized_keys`  You can now log in with the key.

# Setup git

- `sudo apt update`
- `sudo apt install -y git xclip`
- Enter identification (replace with account the keys are associated with):

  - `git config --global user.email "your@email.com"`
  - `git config --global user.name "yourusername"`

- Run the following command:

```
cat > ~/.ssh/config << 'EOF'
host github.com
  HostName github.com
  IdentityFile ~/.ssh/id_rsa
  User git
EOF
```

- Log into https://github.com/
- Go to settings

![alt text](images/GithubMenu.jpg "GithubMenu")

- Navigate to SSH and GPG keys

![alt text](images/GithubSSHkeys.jpg "GithubSSHkeys")

- Copy the contents of the public key file `id_rsa.pub`:

  - `xclip -sel c < ~/.ssh/id_rsa.pub`

- Click `Add SSH key`

- Paste contents of `id_rsa.pub` here

![alt text](images/GithubAddKey.jpg "GithubAddKey")

- Click `Add SSH key`

- `cd ~`
- Clone repository: `git clone git@github.com:Woz4tetra/true_battlebot.git --recursive`
- `cd ~/true_battlebot`
- `git config pull.rebase false`
