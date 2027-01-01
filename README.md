# geophone-manifests

[repo](https://gerrit.googlesource.com/git-repo) manifest for the Geophone
Yocto image.

Branch `wrynose`: **Yocto Project 6.0 "Wrynose"** (LTS, supported until April
2030). Third-party layers are pinned to commits (the same as
`meta-geophone/kas/base.lock.yml`), so a sync is reproducible. Older branches
(`main` = poky master of 2023, `dunfell`, `kirkstone`) are no longer maintained.

The simpler way to build is kas, see
[meta-geophone](https://github.com/geophone-dev/meta-geophone). This manifest
gives the same source tree for people who prefer repo.

# Hardware

* Raspberry Pi 4 (raspberrypi4-64), Raspberry Pi 5 (raspberrypi5)
* Raspberry Pi 3 (raspberrypi3, 32-bit)

# Setup

    repo init -u https://github.com/geophone-dev/geophone-manifests -b wrynose
    repo sync

# Build

    TEMPLATECONF=$PWD/layers/meta-geophone/conf/templates/geophone \
        source layers/openembedded-core/oe-init-build-env build
    # edit MACHINE in conf/local.conf if needed (default raspberrypi4-64)
    bitbake geophone-image

SDK:

    bitbake geophone-image -c populate_sdk

# Updating the pinned commits

Update `meta-geophone/kas/base.lock.yml` with `kas lock kas/base.yml`, then copy
the commits into `default.xml`.

# repo tool

    curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
    chmod +x ~/bin/repo
