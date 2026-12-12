# BUSCH Config

Podman Quadlets Systemd files for BUSCH, my internal web server.

## Summary

All applications running on BUSCH are containerized and run in a rootless Podman Quadlets environment.
This environment does have some rough edges since most containers are designed for a rootful Docker environment.
There are varying fixes for the included containers, most of which revolve around remapping user IDs so file permissions behave.
Baikal is currently the only container with an active permissions issue; its volume cannot be cleanly mounted as the host user.

BUSCH runs a series of services behind the NGINX reverse proxy provided by [linuxserver/SWAG](https://github.com/linuxserver/docker-swag).
While the reverse proxy does not accept connections from the internet, it does use the included Certbot to generate an SSL certificate.
This is possible using the dns validation method.

## Specs

| Component | Model |
| --- | --- |
| OS  | Universal Blue uCore |
| CPU | Intel i5-7500T |
| RAM | 16GB (2x8GB) DDR4 2400MHz | |
| SSD | SkHynix 250GB NVMe |
| SSD | Inland Enterprise 480 GB SSD |
