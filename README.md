# Traefik Whoami on TOS

Traefik Whoami returns HTTP request details and container network information. Use it as a test backend when configuring a reverse proxy.

From the NAS, request `http://127.0.0.1:19241/api` for JSON or `http://127.0.0.1:19241/` for text. A proxy running on the NAS can connect to the same loopback address. Send synthetic headers when testing forwarding behavior. The `/health` endpoint returns the current test status. On upstream Whoami, sending a POST to that endpoint changes the status for subsequent requests.

The package runs Traefik Whoami v1.12.0 on x86-64 and ARM64 using the upstream Docker Hub image with numeric UID and GID 65534. The application has no data volume.

[Upstream documentation](https://github.com/traefik/whoami/tree/v1.12.0) · [Privacy policy](PRIVACY.md)
