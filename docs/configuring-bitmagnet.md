<!--
SPDX-FileCopyrightText: 2020 Aaron Raimist
SPDX-FileCopyrightText: 2020 Chris van Dijk
SPDX-FileCopyrightText: 2020 Dominik Zajac
SPDX-FileCopyrightText: 2020 Mickaël Cornière
SPDX-FileCopyrightText: 2020-2024 MDAD project contributors
SPDX-FileCopyrightText: 2020-2024 Slavi Pantaleev
SPDX-FileCopyrightText: 2022 François Darveau
SPDX-FileCopyrightText: 2022 Julian Foad
SPDX-FileCopyrightText: 2022 Warren Bailey
SPDX-FileCopyrightText: 2023 Antonis Christofides
SPDX-FileCopyrightText: 2023 Felix Stupp
SPDX-FileCopyrightText: 2023 Julian-Samuel Gebühr
SPDX-FileCopyrightText: 2023 Pierre 'McFly' Marty
SPDX-FileCopyrightText: 2024 Thomas Miceli
SPDX-FileCopyrightText: 2024-2026 Suguru Hirahara

SPDX-License-Identifier: AGPL-3.0-or-later
-->

# Setting up bitmagnet

This is an [Ansible](https://www.ansible.com/) role which installs [bitmagnet](https://bitmagnet.io/) to run as a [Docker](https://www.docker.com/) container wrapped in a systemd service.

bitmagnet is a self-hosted BitTorrent indexer, DHT crawler, content classifier and search engine with web UI, GraphQL API and Servarr stack integration.

See the project's [documentation](https://bitmagnet.io/) to learn what bitmagnet does and why it might be useful to you.

>[!NOTE]
> Currently there does not exist a mechanism to limit how many torrents might be crawled. While [this section](https://bitmagnet.io/faq.html#what-are-the-system-requirements-for-bitmagnet) on the FAQ page claims that leaving the service running for several months will have 10 million torrents crawled, whose metadata should take around 80 GB disk space, eventually it will take up all available disk space.

## Prerequisites

To run a bitmagnet instance it is necessary to prepare a [Postgres](https://www.postgresql.org/) database server.

If you are looking for an Ansible role for Postgres, you can check out [ansible-role-postgres](https://github.com/mother-of-all-self-hosting/ansible-role-postgres) maintained by the [Mother-of-All-Self-Hosting (MASH)](https://github.com/mother-of-all-self-hosting) team.

## Adjusting the playbook configuration

To enable bitmagnet with this role, add the following configuration to your `vars.yml` file.

**Note**: the path should be something like `inventory/host_vars/mash.example.com/vars.yml` if you use the [MASH Ansible playbook](https://github.com/mother-of-all-self-hosting/mash-playbook).

```yaml
########################################################################
#                                                                      #
# bitmagnet                                                            #
#                                                                      #
########################################################################

bitmagnet_enabled: true

########################################################################
#                                                                      #
# /bitmagnet                                                           #
#                                                                      #
########################################################################
```

### Set the hostname for the web interface

To enable the bitmagnet's web interface you need to set the hostname as well. To do so, add the following configuration to your `vars.yml` file. Make sure to replace `example.com` with your own value.

```yaml
bitmagnet_hostname: "example.com"
```

After adjusting the hostname, make sure to adjust your DNS records to point the domain to your server.

### Set variables for connecting to a Postgres database server

To have the bitmagnet instance connect to your Postgres server, add the following configuration to your `vars.yml` file.

```yaml
bitmagnet_database_hostname: YOUR_POSTGRES_SERVER_HOSTNAME_HERE
bitmagnet_database_username: YOUR_POSTGRES_SERVER_USERNAME_HERE
bitmagnet_database_password: YOUR_POSTGRES_SERVER_PASSWORD_HERE
bitmagnet_database_name: YOUR_POSTGRES_SERVER_DATABASE_NAME_HERE
```

Make sure to replace values for variables with yours.

### Configuring HTTP Basic authentication

Since there does not exist an authentication system on the web interface, this role is configured to enable the HTTP Basic authentication on Traefik by default, considering the nature of the service. See [this page](https://doc.traefik.io/traefik/reference/routing-configuration/http/middlewares/basicauth/) on the Traefik's documentation for details.

You can use `htpasswd` to generate the user and password pair, which needs to be set to `bitmagnet_container_labels_middleware_basic_auth_users`.

If another authentication service is used or authentication is not required at all, you can disable it by adding the following configuration to your `vars.yml` file:

```yaml
bitmagnet_container_labels_middleware_basic_auth_enabled: false
```

### Configuring DHT crawler's resource

Since the bitmagner DHT crawler can be resource intensive based on various conditions such as hardware (router, internet connection, etc), the default setting of this role is configured so that it uses minimum resource. To have it increased, add the following configuration to your `vars.yml` file:

```yaml
bitmagnet_environment_variables_dht_crawler_scaling_factor: ANY_INTENGER_HERE
```

Make sure to replace `ANY_INTENGER_HERE` with any positive number. For reference, the default value by the service (without our default adjustment) is `10`.

### Enabling TMDB API integration

To enable the [TMDB API](https://developer.themoviedb.org/docs) integration, add the following configuration to your `vars.yml` file:

```yaml
bitmagnet_environment_variables_tmdb_enabled: true
```

### Extending the configuration

There are some additional things you may wish to configure about the service.

Take a look at:

- [`defaults/main.yml`](../defaults/main.yml) for some variables that you can customize via your `vars.yml` file.  You can override settings (even those that don't have dedicated playbook variables) using the `bitmagnet_environment_variables_additional_variables` variable

See [this page](https://bitmagnet.io/setup/configuration.html) on the official documentation for a complete list of bitmagnet's config options that you could put in `bitmagnet_environment_variables_additional_variables`.

## Installing

After configuring the playbook, run the installation command of your playbook as below:

```sh
ansible-playbook -i inventory/hosts setup.yml --tags=setup-all,start
```

If you use the MASH playbook, the shortcut commands with the [`just` program](https://github.com/mother-of-all-self-hosting/mash-playbook/blob/main/docs/just.md) are also available: `just install-all` or `just setup-all`

## Usage

After running the command for installation, bitmagnet becomes available at the specified hostname like `https://example.com`.

## Troubleshooting

FAQ is available on [this page](https://bitmagnet.io/faq.html).

### Check the service's logs

You can find the logs in [systemd-journald](https://www.freedesktop.org/software/systemd/man/systemd-journald.service.html) by logging in to the server with SSH and running `journalctl -fu bitmagnet` (or how you/your playbook named the service, e.g. `mash-bitmagnet`).

#### Increase logging verbosity

If you want to increase the verbosity, add the following configuration to your `vars.yml` file:

```yaml
bitmagnet_environment_variables_log_level: debug
```
