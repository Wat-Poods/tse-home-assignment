# Take Home Assignment for Technical Support Engineer Role

*(this is my first ansible playbook, so please be kind)*

## Local Setup

### Clone Repo

1. Copy the code thing to you clipboard
2. On local machine, run `git clone $paste-clipboard`

### Set up credentials locally

1. Run `ansible-vault create vars/vault.yml`
2. Set vaults password
3. In text editor that comes up, paste:
```
linode_api_token: "api-token"
linode_root_pass: "superawesomeandbrawnypassword"
ssh_public_key: "$ssh-ed25519 AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA-real-m0n$ters"
ssh_private_key_path: "/path/to/private/key/on/local/machine/so/ansible/can/find/it"
```

    - Make sure to change each item with *your* creds/passwords

## Run
1. Run `ansible-playbook deploy.yml --ask-vault-pass`
2. Enter the vault password that was just set up
3. Watch playbook run
4. profit!, or ask a trusted friend or Google what errors you might encounter mean.



