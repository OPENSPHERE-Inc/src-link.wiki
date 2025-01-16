## OBS Studio & Plugin

Windows x64, MacOS Universal, and Linux x64 platforms are supported.

SRC-Link is a system based on OBS Studio. Before using SRC-Link, please install OBS Studio on your system.

On MacOS and Linux, we currently support up to OBS Studio 30.2.3.

[Download OBS Studio](https://obsproject.com/)

Next, the SRC-Link plug-in must be installed; SRC-Link is open source software that can be downloaded for free.

NOTE: Both host and guest must be installed.

[Download SRC-Link Plugin](https://github.com/OPENSPHERE-Inc/src-link/releases)

## Network

### Both of Host and Guest

Fast Internet connection is required.

### For Host

Fast Internet connection with public IP address is required

If you are using a FW or NAT router, one or more UDP ports must be open. The port numbers can be configured in the SRC-Link plug-in configuration window.

The number of ports is equal to the number of inputs.
(e.g. If you have 4 slots which have 2 sources each, you need to open 8 ports.)

> By linking an external relay server, it is possible to receive video as a host even in environments where ports cannot be opened or public IP addresses are not to be announced for security reasons. [Click here for installation guide](https://src-link.live/docs/relay-server)

## Web browser

SRC-Link Control Panel is a web application that can be accessed from a web browser.

**Below browsers are confirmed on our hand.**

### On Desktop

- Google Chrome 131.0.6778.70
- Microsoft Edge 131.0.2903.51
- Firefox 132.0.2

### On Android

- Google Chrome 130.0.6723.103
- Firefox 132.0.2 (Build #2016055415)
- Microsoft Edge 103.0.2849.80

### On iOS

- Safari 604.1
- Google Chrome 131.0.6778.73
- Firefox 132.1 (47104)
- Microsoft Edge 130.0.2849.80
