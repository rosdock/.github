## rosdock

**See what runs on your Docker hosts, in one place.**

rosdock is a self-hosted overview for a homelab or a small company: a server with a web UI, and a small agent on each Docker host. It shows the containers, volumes, images and networks of every host, how they connect, which reverse proxy routes lead where, what may need a look, and which images have an update.

- Server and agent are single images without a shell, for amd64, arm64 and 32-bit ARM.
- Agents connect to the server, never the other way round, with post-quantum cryptography.
- The UI loads nothing from the internet: no fonts, scripts or images from other servers.
- English and German.

rosdock is being rebuilt. The first version, `v0.1.0`, will be a preview: it shows, but does not manage stacks yet.

→ [rosdock/rosdock](https://github.com/rosdock/rosdock): code, images and how to start
