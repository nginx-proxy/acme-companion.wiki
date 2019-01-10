### Welcome to the letsencrypt-nginx-proxy-companion wiki!

***

**letsencrypt-nginx-proxy-companion** is a lightweight companion container for [**nginx-proxy**](https://github.com/jwilder/nginx-proxy).

It handles the automated creation, renewal and use of Let's Encrypt certificates for proxyed Docker containers.

Please note that [letsencrypt-nginx-proxy-companion does not work with ACME v2 endpoints yet](https://github.com/JrCs/docker-letsencrypt-nginx-proxy-companion/issues/319).

### Features:
* Automated creation/renewal of Let's Encrypt (or other ACME CAs) certificates using [**simp_le**](https://github.com/zenhack/simp_le).
* Let's Encrypt / ACME domain validation through `http-01` challenge only.
* Automated update and reload of nginx config on certificate creation/renewal.
* Support creation of Multi-Domain (SAN) Certificates.
* Creation of a Strong Diffie-Hellman Group at startup.
* Work with all versions of docker.

### Requirements:
* Your host **must** be publicly reachable on **both** port `80` and `443`.
* Check your firewall rules and **do not attempt to block port `80`** as that will prevent `http-01` challenges from completing.
* For the same reason, you can't use nginx-proxy's [`HTTPS_METHOD=nohttp`](https://github.com/jwilder/nginx-proxy#how-ssl-support-works).
* The (sub)domains you want to issue certificates for must correctly resolve to the host.
* Your DNS provider must [answers correctly to CAA record requests](https://letsencrypt.org/docs/caa/).
* If your (sub)domains have AAAA records set, the host must be publicly reachable over IPv6 on port `80` and `443`.

#### Usage:

[Basic (two containers).](https://github.com/JrCs/docker-letsencrypt-nginx-proxy-companion/wiki/Basic-usage)

[Advanced (three containers).](https://github.com/JrCs/docker-letsencrypt-nginx-proxy-companion/wiki/Advanced-usage)

[Getting containers IDs](https://github.com/JrCs/docker-letsencrypt-nginx-proxy-companion/wiki/Getting-containers-IDs)

[with Docker Compose](https://github.com/JrCs/docker-letsencrypt-nginx-proxy-companion/wiki/Docker-Compose)

[Container utilities](https://github.com/JrCs/docker-letsencrypt-nginx-proxy-companion/wiki/Container-utilities)

#### Additional configuration:

[Let's Encrypt / ACME](https://github.com/JrCs/docker-letsencrypt-nginx-proxy-companion/wiki/Let's-Encrypt-and-ACME)

[Container configuration](https://github.com/JrCs/docker-letsencrypt-nginx-proxy-companion/wiki/Container-configuration)

[Persistent data](https://github.com/JrCs/docker-letsencrypt-nginx-proxy-companion/wiki/Persistent-data)

[Standalone certificates](https://github.com/JrCs/docker-letsencrypt-nginx-proxy-companion/wiki/Standalone-certificates-(beta)) **(Beta)**

#### Troubleshooting:

[Invalid / failing authorizations](https://github.com/JrCs/docker-letsencrypt-nginx-proxy-companion/wiki/Invalid-authorizations)