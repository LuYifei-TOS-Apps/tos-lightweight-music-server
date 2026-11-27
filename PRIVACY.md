# Lightweight Music Server on TOS privacy policy

The NAS administrator operates the service. Lightweight Music Server reads the music and tags in the configured library to build its catalog and serve audio. Users, password hashes, listening activity, playlists, API keys and cached library information are stored in the TOS application data directory. Anyone with access to the music directory can read the original files.

The built-in web player uses the NAS connection. Optional services such as Last.fm scrobbling send account authorization and track information to the provider when configured. Docker Hub receives connection metadata when the NAS downloads the package's image.

The administrator can manage local users and stored API keys in the application. Stop the service when backing up or removing application data. Contact the NAS administrator for data requests and use the [package repository](https://github.com/LuYifei-TOS-Apps/tos-lightweight-music-server/issues) for packaging issues.
