# torbox wiki

_torbox_ is designed with minimalism and orthogonality in mind. As such, you are encouraged to use torbox's subcommands in conjunction with other Unix tools.

#### Downloading everything in your torbox

```shell
torbox list --json | torbox download
```

#### Selecting a torrent by the name _FOO_

This example uses `jq` to filter the torrent listings to only that which has the name _FOO_.

```shell
torbox list --json | jq '.data |= map(select(.name == "FOO"))' | torbox download
```

#### Selecting a torrent whose name contains _FOO_

This example, like the previous example, uses `jq` to filter torrent listings, but with less precision because it uses the `contains` filter. You may wish to use this snippet if you can only recall a unique keyword of the name instead of the exact full name.

```shell
torbox list --json | jq '.data |= map(select(.name | contains("FOO")))' | torbox download
```

#### Selecting a torrent and file(s) by a particular name

This example uses `jq` to filter the torrent listings _and_ the files in that torrent listing. You may wish to use this snippet to control the download process even further by ignoring certain files, because they were already downloaded, they are unwanted, or some other reason.

```shell
torbox list --json \
| jq '.data |= map(select(.name | contains("FOO"))) | .data[0].files |= map(select(.name | contains("BAR")))' \
| torbox download
```