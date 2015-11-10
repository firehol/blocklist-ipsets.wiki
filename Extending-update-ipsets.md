You can extend `update-ipsets` to download you IP lists.

There are 3 directories that are consulted for additional IP lists definitions:

1. `/etc/firehol/ipsets.d`
2. `/usr/share/firehol/ipsets.d`
3. `~/.update-ipsets/ipsets.d`

In any of the above directories, you can place `*.conf` files, each describing one or more IP lists.

Here is what each of these files can contain:

## IP list definitions

IP lists are defined with the `update` command.
This is the template:

```sh
update `name` `mins` `history` `ipv` `limit` \
    `url` \
    `processor` \
    `category` \
    `info` \
    `maintainer` `maintainer_url`
```

#### `name`

Is the `name` of the IP list.

The `name` uniquely identifies the IP list and controls the filenames that will be generated.

#### `mins`

`mins` is the update frequency of the list, in minutes. `update-ipsets` will not attempt to download again an IP list if `mins` minutes have not passed since the modification time of the last downloaded file.

The modification time of the file at the maintainer's site is copied to the local file when it is downloaded. For example, if you download IP list named `A`, the file `A.source` that will be generated will have the modification time of the file as it is stored at the maintainer's site.
