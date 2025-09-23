# Authentication

## General troubleshooting tips

1. Remove cookiejar with session cookies before any auth attempt:
   * Run `rm ~/.local/state/osc/cookiejar`

2. Run osc in the debug mode
   * Add the following options to `osc`: `--debug --http-full-debug`
   * :exclamation: Do not share the output with anyone, it contains sensitive information such as passwords and session cookies!

## SSH

1. Make sure the system time is accurate.
   * Run `timedatectl` to check if your time zone is set correctly
   * Run `sudo timedatectl set-timezone <your-timezone>` (e.g. Europe/Prague) if the time zone needs a fix
   * Run `sudo chronyc makestep` to sync time with the time servers

2. Make sure the apiurl is correct.
   * The apiurl should start with `api.`, for example `https://api.opensuse.org`
   * `https://build.opensuse.org` is not an API, it's a web frontend.

3. If using `git-obs`, make sure the ssh key is available to ssh (ssh doesn't automatically use all keys found in `~/.ssh`, see `man ssh` for the default list of tried identity files):
   * Either add the private key to ssh-agent: `ssh-add <private-key-path>`
   * Or configure path to the private key: `git-obs login update <login> --new-ssh-key <private-key-path>`

# Git
If `osc co` or `git-obs repo clone` fails to checkout a package that is managed in Git, check `~/.ssh/ssh_config` for possible misconfigurations.

# Network

## HTTP Error 408: Request Timeout

1. If you're using VPN, make sure MTU is set correctly.
   * Run `ip a` and look for the `mtu` value of your VPN interface (e.g. `tun0`). It should be lower than 1500.
   * Start with setting MTU to 1360. If it doesn't help, try a slightly lower value:
     * OpenVPN: `tun-mtu 1360`
     * NetworkManager: `tunnel-mtu=1360`


# Performance

1. Overall slowness might be caused by a full file system.
   * Free up some disk space, ideally to 90%+ free.
   * The slow down is also amplified when running in a container that uses overlayfs.
