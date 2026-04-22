
# ansible-deploy-tpot
###SSH Key Handling (Azure requirement)

When deploying VMs on Azure, only a private key (`.pem`) is provided.

This project automatically:
- Generates the corresponding public key (`.pub`) from the private key
- Installs it for SSH authentication (root / deployer)



```bash
ssh-keygen -y -f your_key.pem > your_key.pem.pub
```

To manage

```bash
ssh -i sweden_key.pem root@your_public_ip -p 64295
```
Add your wireguard files to files wirguard

