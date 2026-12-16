This repository contains the debian/ubuntu package configuration and automation for building Redis source and binary packages, then publishing them to the official packages.redis.io repositories for Ubuntu and Debian.

The Debian package is derived from work done by [Chris Lea](https://github.com/chrislea).

## Redis Open Source - Install using Debian Advanced Package Tool (APT)

Run the following commands:
```sh
sudo apt-get update
sudo apt-get install lsb-release curl gpg
curl -fsSL https://packages.redis.io/keys/deb | sudo gpg --dearmor --yes -o /usr/share/keyrings/redis-archive-keyring.gpg
sudo chmod 644 /usr/share/keyrings/redis-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/redis-archive-keyring.gpg] https://packages.redis.io/deb $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/redis.list
sudo apt-get update
sudo apt-get install redis
```

The repository signing key has the fingerprint `7D18B3118601AE8E7164060C1DAFBC586C45B649`. To check it:
`gpg --show-keys /usr/share/keyrings/redis-archive-keyring.gpg`.

> [!TIP]
> The most recent version of Redis Open Source will be installed, along with
> `redis-tools`.
>
> To install an earlier release series, first add the repository as shown above,
> but do not install `redis` yet. Create `/etc/apt/preferences.d/redis` to pin
> the mainline version you want to install. For example, to install the latest
> Redis Open Source 7.4 package:
> ```text
> Package: redis redis-server redis-sentinel redis-tools
> Pin: version 6:7.4.*
> Pin-Priority: 1001
> ```
>
> Then install Redis:
> ```sh
> sudo apt-get install redis
> ```
>
> With this preference file, APT installs the latest package matching the pinned
> `7.4` release series.
>
> You can list the available versions with:
> ```sh
> apt policy redis
> ```
>
> To install an exact package version instead, note the full version string
> from the command above and explicitly install all Redis packages using that
> same version. For example, on Ubuntu 22.04 (Jammy), to install Redis Open
> Source 7.4.9:
> ```sh
> sudo apt-get install \
>   redis=6:7.4.9-1rl1~jammy1 \
>   redis-server=6:7.4.9-1rl1~jammy1 \
>   redis-sentinel=6:7.4.9-1rl1~jammy1 \
>   redis-tools=6:7.4.9-1rl1~jammy1
> ```

## Signing key change

The key that used to sign the packages on packages.redis.io has been **compromised and is revoked**:

| | |
|---|---|
| Fingerprint | `5431 8FA4 052D 1E61 A6B6  F7BB 5F43 49D6 BF53 AA0C` |
| Key ID | `5F4349D6BF53AA0C` |
| Downloaded from | `https://packages.redis.io/gpg` |

Since December 16, 2026, https://packages.redis.io/deb is signed with a new key, and all existing package
versions were re-signed with it. If you installed the old key, remove it. This does not remove or
stop any installed package.

Find every file that holds the old key:

```sh
for f in /usr/share/keyrings/* /etc/apt/keyrings/* /etc/apt/trusted.gpg /etc/apt/trusted.gpg.d/*; do
  gpg --show-keys "$f" 2>/dev/null | grep -q 54318FA4052D1E61A6B6F7BB5F4349D6BF53AA0C && echo "$f"
done
```

Remove each file it prints, except `/etc/apt/trusted.gpg`: for that one, run
`sudo apt-key del 5F4349D6BF53AA0C`.

Then proceed with the [installation](#redis-open-source---install-using-debian-advanced-package-tool-apt)
above. It installs the new key and replaces the old source file. In Dockerfiles and scripts,
replace `https://packages.redis.io/gpg` with `https://packages.redis.io/keys/deb`.

### Typical errors while the old key is still configured

With gpgv (Ubuntu, Debian 12 and older):

```text
W: GPG error: https://packages.redis.io/deb jammy InRelease: The following signatures couldn't be verified because the public key is not available: NO_PUBKEY 1DAFBC586C45B649
E: The repository 'https://packages.redis.io/deb jammy InRelease' is not signed.
```

With sqv (Debian 13 and newer):

```text
W: OpenPGP signature verification failed: https://packages.redis.io/deb trixie InRelease: Sub-process /usr/bin/sqv returned an error code (1), error message is: Missing key 7D18B3118601AE8E7164060C1DAFBC586C45B649, which is needed to verify signature.
E: The repository 'https://packages.redis.io/deb trixie InRelease' is not signed.
```

Both mean that the new key is not installed: remove the old key and install as described above.

## Starting Redis

To start Redis using systemd:

```sh
sudo systemctl start redis-server
```

This starts `redis-server` with the configuration file at `/etc/redis/redis.conf`.

> [!TIP]
> To ensure Redis starts automatically at boot time, enable the service:
>
> ```sh
> sudo systemctl enable redis-server
> ```

### Starting Redis manually

In environments where systemd is not available, such as containers, you can start `redis-server` manually:

```sh
redis-server /etc/redis/redis.conf --daemonize yes
```

When started this way, `redis-server` runs in the background, uses `/etc/redis/redis.conf`, writes its PID to `/run/redis.pid`, and redirects its output to `/var/log/redis/redis-server.log`.


## Supported Operating Systems

Redis officially tests the latest version of this distribution against the following OSes:

- Ubuntu 26.04 (Resolute Raccoon)
- Ubuntu 24.04 (Noble Numbat)
- Ubuntu 22.04 (Jammy Jellyfish)
- Debian 13 (Trixie)
- Debian 12 (Bookworm)
