# Add an SSH key to GitHub

These commands use a Linux shell.

## 1. Check for an existing key

```sh
ls -al ~/.ssh
```

If you already have a key pair you want to use, such as `id_rsa` and `id_rsa.pub`, skip to step 3. If the directory doesn't exist, continue to step 2.

## 2. Generate a key

```sh
ssh-keygen -t rsa -b 4096 -C ""
```

Press Enter to accept the default location if it's available, then choose a passphrase. If the filename is already in use, choose a different name to keep the existing key. Use your chosen filename in the remaining commands.

## 3. Load the key and copy the public key (optional)

If an SSH agent is already running, skip the first command.

```sh
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_rsa
cat ~/.ssh/id_rsa.pub
```

Copy the entire line printed by `cat`. The `.pub` file is the public key. Keep the private key on your machine.

## 4. Configure SSH for GitHub

Add this block to `~/.ssh/config`. If a `Host github.com` block already exists, update it in place.

```sshconfig
Host github.com
  User git
  HostName github.com
  IdentitiesOnly yes
  ForwardAgent yes
  IdentityFile ~/.ssh/id_rsa
```

If you saved the key under a different filename, set `IdentityFile` to that private key's path.

## 5. Add the public key to GitHub

1. Sign in and open **Settings → SSH and GPG keys**. [GitHub SSH key settings](https://github.com/settings/keys)
2. Click **New SSH key**, enter a title that identifies your device, and select **Authentication Key**.
3. Paste the public key into the **Key** field and click **Add SSH key**.

## 6. Test the connection

```sh
ssh -T git@github.com
```

On your first connection, compare the displayed host fingerprint with GitHub's published fingerprint before accepting it. A successful test displays your GitHub username and confirms that you authenticated. [GitHub's SSH host fingerprints](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints)

To use SSH with Git, choose the repository's SSH URL, such as `git@github.com:OWNER/REPO.git`.

[GitHub's SSH setup documentation](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)
