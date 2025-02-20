## Problem:
When attempting to connect to the OpenVPN server, the following error was encountered:

![image](https://github.com/user-attachments/assets/a67d2587-a26a-4dd1-b4c0-2714a4fcfe70)


```
VERIFY ERROR: depth=0, error=certificate has expired: CN=vpn.eeqan.uk, serial=263007241493041459499086823688407202233
OpenSSL: error:0A000086:SSL routines::certificate verify failed:
TLS_ERROR: BIO read tls_read_plaintext error
TLS Error: TLS object -> incoming plaintext read error
TLS Error: TLS handshake failed
SIGUSR1[soft,tls-error] received, process restarting
This error indicates that the VPN certificate has expired, causing the TLS handshake to fail.
```

## Solution:
To resolve the expired certificate issue for an OpenVPN server running in a Docker container, follow these steps:

1. Access the Docker Container:

   ```sh
   sudo docker exec -it openvpn /bin/bash
   ```
1. Backup Existing Certificates:

   ```sh
   mv /etc/openvpn/pki/reqs/vpn.eeqan.uk.req /etc/openvpn/pki/reqs/vpn.eeqan.uk.req.backup
   mv /etc/openvpn/pki/private/vpn.eeqan.uk.key /etc/openvpn/pki/private/vpn.eeqan.uk.key.backup
   mv /etc/openvpn/pki/issued/vpn.eeqan.uk.crt /etc/openvpn/pki/issued/vpn.eeqan.uk.crt.backup
   ```

1. Generate a New Certificate:

   ```sh
   cd /etc/openvpn
   easyrsa build-server-full vpn.eeqan.uk nopass
   ```
   When prompted, enter the passphrase for `/etc/openvpn/pki/private/ca.key`. This is the passphrase that was created when setting up the OpenVPN server.

1. Restart the Docker Container:

   ```sh
   docker-compose down
   docker-compose up -d
   ```

These steps will create a new certificate and restart the OpenVPN server with the updated certificate.