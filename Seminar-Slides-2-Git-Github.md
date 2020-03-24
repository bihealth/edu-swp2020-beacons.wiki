---
marp: true
---

# Git and GitHub

---

## Preparation: SSH Keys

---

## SSH and Git

- Over the network, Git can use two "transports": SSH (secure shell) and HTTP(S) (hyper text transfer protocol, just like your browser).
- Usage of SSH has various advantage, most importantly that SSH private/public keys can be used.
- There is [good documentation at GitHub.com](https://help.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh)
- You will need to do the following things once:
    1. Create an SSH key pair if you don't have one already.
    2. Upload the public key to GitHub.

---

### Creating Keys Mac/Linux

1. Check whether the public/private key pair is there:

    ```bash
    host:~$ ls -lh ~/.ssh/
    total 32K
    -rw------- 1 manuel manuel 3.3K Apr 13  2019 id_rsa
    -rw------- 1 manuel manuel  740 Apr 13  2019 id_rsa.pub
    ```

    You need to make sure that you have `id_rsa` and `id_rsa.pub`

2. If it's missing use the `ssh-keygen` to create them.

    - Make sure to assign a passphrase for encrypting the key.

- This should also work for "Git Shell" on Windows (GitHub app)
- Things might be different for other Git distributions on Windows.

---

### What the SSH?

- SSH is the "secure shell" and a means to connect to remote machines over a secure connections.
- For this **asymmetric encryption** is used which has a **public** and a **private** key. Data encrypted with the private key can be decrypted with the public key.
- It is infeasible to guess the private key from the public key or encrypt data for the public key without the private key. Thus, the public/private key pair can also be used for authenticating with the remote side.
- If you put your public SSH key on GitHub, you will be able to use Git with a matching private key.
- Also, **anyone who knows your private key** can do this, so keep the private key secure. **Thus, encrypt it with a pass phrase.**

---

### SSH Key Agent (1)

- If you key is encrypted (it should be), you will get a prompt `Enter passphrase for /home/user/.ssh/id_rsa` when using SSH.
    - This is inconvenient.
    - SSH (key) agents have been introduced to help you. They keep the decrypted private key in memory and make it available.
- If you have a properly configured desktop Linux then this is done transparently. The first time you use your key, you will need to enter the passphrase (usually using a GUI window and not on the console) and then it's saved until you logout.
- Git Shell for Windows forces you to enter they key once in the beginning.
- Your mileage might vary for Windows/Mac (on Mac, you can use the central key chain).
- Again, [GitHub has good docs](https://help.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)

---

### SSH Key Agent (2)

- The raw/old school way to do this is to start the agent yourself ("if everything else fails")
- Type `eval $(ssh-agent -s)` on the prompt. This wills start the agent process in the background and set environment variables so your terminal knows how to communicate with it (via sockets).
- Now, you can add the key with `ssh-add`. You will have to enter the passphrase and afterwards, you can use SSH without entering your pass phrase.

---

### SSH Key Agent (3)

Here is the output of `ssh-agent-s`, the `eval` from the command from above will just evaluate (read: execute) these commands in your current shell.

```bash
host:~$ ssh-agent -s
SSH_AUTH_SOCK=/tmp/ssh-msfCGLVJPhCA/agent.758; export SSH_AUTH_SOCK;
SSH_AGENT_PID=759; export SSH_AGENT_PID;
echo Agent pid 759;
```

---

### Adding the Key to GitHub

- Click your profile icon on the top right corner.
- Select `Settings`.
- Select `SSH and GPG keys` on the left.
- Click `New SSH key`.
- Copy and paste the contents of the file `~/.ssh/id_rsa.pub` into the "key" box.
- Click `Add SSH key`.
- Your public keys will be visible on
    - `https://github.com/YOUR_USER.keys`

---

### Testing It

You can now test your setup by cloning the repository:

```
host:~$ git clone git@github.com:bihealth/edu-swp2020-beacons.git
Cloning into 'edu-swp2020-beacons'...
remote: Enumerating objects: 4, done.
remote: Counting objects: 100% (4/4), done.
remote: Compressing objects: 100% (3/3), done.
remote: Total 4 (delta 0), reused 4 (delta 0), pack-reused 0
Receiving objects: 100% (4/4), done.
host:~$
```

---

## Git and Branching

---

### Repositories, Branches, and Tags

---

### Forking on GitHub

---

### The Case Against Forking

---

### The Historian: `git log`

---

### A Simple Branching Model

---

### The GitHub Pull Request Cycle
