# @cldmv/digby-ext-proxy

The reverse-proxy extension of [Digby](https://github.com/CLDMV/digby): a [`@cldmv/rummage`](https://github.com/CLDMV/rummage#readme) extension.

Digby replaces traefik as the homelab's front door (CLDMV/digby#49): TLS on 80/443 from Digby's own certificates, host/SNI routing to the Docker-only backends, per-source domain allow lists shared with views (CLDMV/digby#47, #48), and routes kept current from what rummage's deploy reports (CLDMV/digby#46). Traefik is removed once the proxy reaches parity with it.

The project is in active pre-release development on the [`dev`](https://github.com/CLDMV/digby-ext-proxy/tree/dev) branch. `master` carries only the v4 CI wiring until the first release.

## License

[Apache-2.0](./LICENSE)
