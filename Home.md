# torbox wiki

_torbox_ is designed with minimalism and orthogonality in mind. As such, you are encouraged to use torbox's subcommands in conjunction. See the following examples for common patterns:

#### Downloading a torrent by the name _FOO_

```shell
torbox list --json | jq '.data = [.data[] | select(.name == "FOO")]' | torbox download
```

#### Downloading a torrent whose name contains _FOO_

```shell
torbox list --json | jq '.data = [.data[] | select(.name | contains("FOO"))]' | torbox download
```