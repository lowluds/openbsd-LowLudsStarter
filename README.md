# LowLudsStarter for OpenBSD

This checkout combines the CA2 OpenBSD dependencies with the [shared project source](https://github.com/lowluds/LowLudsStarter-source) used by the [Windows suite](https://github.com/lowluds/windows-LowLudsStarter).

## Get the projects

    git clone --recurse-submodules https://github.com/lowluds/openbsd-LowLudsStarter.git
    cd openbsd-LowLudsStarter/source/LowLudsStarter

Ghost Run, Route Lens and Frame Inspector are in this directory. Their included Windows build scripts do not build the examples on OpenBSD.

## Update an existing checkout

From the repository root with a clean working tree, run these commands to get the versions pinned by the suite.

    git pull --ff-only
    git submodule update --init --recursive

Each platform pins its own revision of the shared source repository. After publishing changes there, update the source pointer in each suite that should use them.
