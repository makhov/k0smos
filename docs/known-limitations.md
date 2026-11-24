# Limits

What k0smos deliberately does not do, so you can design around it.

## No in-place upgrades

There is no A/B update, no package manager, and no API to change a running
system. To move to a new k0s release, deploy the new artifact and replace the
machines through whatever rolls them out — Cluster API, your hypervisor, or
`machine rm` followed by `machine up` locally.

## No shell, no SSH

A running node cannot be logged into. Everything a node has to say goes to its
console, and everything it needs to be told arrives on its cloud-init drive
before boot.

Plan for console access on every machine: `k0smosctl machine logs` locally,
the VMI serial console on KubeVirt, serial-over-LAN or the BMC elsewhere.
Application logs stay Kubernetes logs — collect them through the cluster.

## Cloud-init is a subset, and nothing is executed

`write_files`, the hostname, the network settings, the k0s role, and extra disks
from `fs_setup` and `mounts` are applied.
A small set of `runcmd` verbs is *interpreted* — `mkdir`, `chmod`, `chown`,
`ln -s`, and `k0s install` — but no command from a drive is ever executed as a
process.

Bootstrap data that depends on a shell, package installation, `curl`, pipes or
redirection will not work. Unrecognised entries are reported on the console as
`UNSUPPORTED runcmd` and skipped. See
[machine configuration](usage/cloud-init.md).

## The root is verified, but not attested

The metal image's root partition carries a dm-verity hash tree, so a machine
whose disk was altered stops at the mount rather than booting. The root hash it
is checked against travels in `grub.cfg` on the ESP, which nothing signs, so
this catches a changed root and not a substituted image. Anchoring it in
hardware needs a signed UKI and an enrolled Secure Boot key; see
[what the chain verifies](design/boot-chain.md#what-the-chain-verifies).

## Everything in the node runs as root

The image is kept small by immutability and the absence of general-purpose
tools, not by process-level isolation.

## k0smosctl is for local machines

`k0smosctl` manages machines it started under QEMU on this host. It does not
manage remote KubeVirt VMs or physical servers; use the platform's own tooling
and obtain cluster access from the management cluster or the API endpoint.

## One k0s release per k0smos release

There is no separate OS version to pair with a k0s version, and no way to run a
k0s version other than the one inside the artifact. Choosing a k0s release means
choosing a k0smos release.

## No published public-cloud images

There is no AMI, Azure image, or GCP image in a release. The `raw.zst` asset
imports into one ([building an AMI](usage/cloud-init.md#building-an-ami)), but
nothing publishes or shares it for you.

EC2 instance metadata is read, so an EC2 node takes its configuration the same
way as one with a cloud-init drive. GCP and Azure metadata are not read yet, so
a machine there boots on whatever its image's kernel command line says and
nothing more.
