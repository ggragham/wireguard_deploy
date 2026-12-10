WireGuard Role
=========

Install and config WireGuard VPN server.

Requirements
------------

- Docker is installed or a Docker Ansible role is applied (see [Docker Installation Guide](https://docs.docker.com/engine/install/)).
- NGINX is installed or an NGINX Ansible role is applied (see [NGINX Installation Guide](https://nginx.org/en/docs/install.html)).
- Authelia is installed or an Authelia Ansible role is applied (optional, for added security features; see [Authelia Installation Guide](https://authelia.com/integration/prologue/get-started/)).

Role Variables
--------------

```yml
## External Environment Variables
DOMAIN_NAME: example.com  # Domain name of your server.
DNS_SERVER_INSTALL: true  # Enable or disable DNS Server installation.

## WebUI credentials, VPN port, address range and DNS are applied on the first start only.
## Further changes and other settings (MTU, hooks, etc.) are made in the WebUI Admin Panel.

## Essential Environment Variables
WG_DOCKER_IMAGE_VERSION: 15  # WireGuard Docker image version.
WG_UI_USERNAME: admin  # WebUI Username.
WG_UI_PASSWORD: foobar123456  # WebUI Password (at least 12 characters).

## Optional Environment Variables
WG_PORT: 51820  # The public UDP port of VPN server.
WG_DEFAULT_ADDRESS: 10.8.0.0/24  # Clients IP address range.
WG_DEFAULT_DNS: 1.1.1.1, 1.0.0.1  # DNS servers for clients (used if DNS role is not installed).

## Advanced Environment Variables
## Define extra ports to expose (optional).
## Use the format: - host_port:container_port
WG_ADDITIONAL_PORTS:
  - 1234:1234
```

Dependencies
------------

```yml
dependencies:
  - role: docker
  - role: nginx
  - role: authelia  # Optional.
```

Example Playbook
----------------

```yml
  - hosts: servers
    roles:
       - role: wireguard
```

License
-------

GPL

Author Information
------------------

[Grell Gragham](https://github.com/ggragham)
