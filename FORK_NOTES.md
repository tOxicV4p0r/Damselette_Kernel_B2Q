# F711BXXSJJZH3 build branch

Branch `f711bxxsjjzh3` = upstream rizalefendii/Damselette_Kernel_B2Q at 9c72ec63 (integration + build fixes only),
retargeted to Samsung firmware F711BXXSJJZH3:

- CONFIG_LOCALVERSION -qgki-30959342-abF711BXXSJJZH3
- CI exports vmlinux CRCs, System.map and Image sha256

Not included from upstream main: GPU OC/UV, MST pinctrl GPIO reserve, selinux_hide/af_unix jdwp rework, getpriority UID hiding.
