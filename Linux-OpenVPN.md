# Overview
This script helps reduce the number of keystrokes and improving the command to connect to an OpenVPN server to something a bit more intuitive

**Before**:
`openvpn --config /etc/openvpn/vpnloc/yourCert.ovpn`

**After**:
`adaptvpn connect`

# Setup
1. Copy _yourScript.sh_ to **/usr/bin/**
2. Make _yourScript.sh_ executable with `chmod +x yourScript.sh`
3. You should now be able to run the terminal command `~$ yourScript`

# How to Use
1. To connect to your VPN network type: `adaptvpn connect`
2. To disconnect from _all_ VPN networks type: `adaptvpn disconnect` 