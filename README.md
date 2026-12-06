<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo/oriste-on-dark.svg">
    <img src="assets/logo/oriste-on-light.svg" alt="Oriste" height="64">
  </picture>
</p>

# Oriste

A free, self-hosted helpdesk: every ticket, request, and conversation in one place.

Oriste is at its very beginning: this repository holds the tooling, CI, and documentation, and no application code yet.

- **Free to self-host, with every feature.** Run it on your own server, including for your company's support, at no cost. Oriste Cloud, a paid hosted version, is planned for teams that would rather not run a server.
- **One thread per request.** A ticket, a request, and a conversation are the same thing, whatever channel it arrived on.
- **Libraries to build on.** Client SDKs, widgets, and integrations will be published to npm under `@oriste/*`.

## Repository

- `assets/`: the logo files, described in the [brand guidelines](docs/guidelines/brand.md#logo).
- `docs/`: the guidelines, specifications, and references the code follows.

## Development

```sh
nvm install
pnpm install
pnpm verify
```

`pnpm verify` runs every check CI runs. [Tooling](docs/tooling.md) describes each command.

## Documentation

- [Contributing](CONTRIBUTING.md): setup, branches, commits, validation, pull requests, and releases.
- [Agent instructions](AGENTS.md): how AI agents work in this repository.
- [Documentation](docs/README.md): the guidelines, specifications, and references.
- [Security](SECURITY.md): how to report a vulnerability.

## License

Oriste is source-available under the [Sustainable Use License](LICENSE.md): free to use, change, and self-host, including for your own business, but not to sell or to offer as a paid service. Client libraries published to npm are MIT. [Licensing](docs/licensing.md) explains what each allows and why.
