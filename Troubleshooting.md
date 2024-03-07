# Authentication

## SSH

1. Make sure the system time is accurate.
   * Run `sudo chronyc makestep` to sync time with the time servers

# Network

## HTTP Error 408: Request Timeout

1. If you're using VPN, make sure MTU is set correctly.
   * Run `ip a` and look for the `mtu` value of your VPN interface (e.g. `tun0`). It should be lower than 1500.
   * Start with setting MTU to 1360. If it doesn't help, try a slightly lower value:
     * OpenVPN: `tun-mtu 1360`
     * NetworkManager: `tunnel-mtu=1360`
  