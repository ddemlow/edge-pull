# HyperCore runner VM

`deploy_vm.yml` makes sure one Ubuntu VM exists on a HyperCore cluster. That VM then applies `runner.yml` to itself with
`ansible-pull` every few minutes. Running `deploy_vm.yml` again never changes, restarts or deletes a finished VM.

Keep addresses, names and passwords out of this repo. Pass them in a variables file and the environment:

```yaml
hc_nodes: [192.0.2.11, 192.0.2.12, 192.0.2.13]   # every node of the cluster; checked before anything is changed
vm_name: site1-runner
vm_vcpu: 2
vm_memory: 2 GB
vm_disk: 20 GB
vm_vlan: 0
vm_tags: [runner]
vm_labels: {}
ssh_import: ["gh:your-github-name"]
image:
  name: ubuntu-24.04-20261215
  url: https://cloud-images.ubuntu.com/noble/20261215/noble-server-cloudimg-amd64.img
  sha256sums: https://cloud-images.ubuntu.com/noble/20261215/SHA256SUMS
pull: {repo: "https://github.com/ddemlow/edge-pull.git", branch: main, playbook: hypercore-runner/runner.yml, minutes: 10}
```

```bash
export SC_USERNAME=... SC_PASSWORD=... VM_PASSWORD=...
ansible-playbook -e @site.yml deploy_vm.yml
```

Needs the `scale_computing.hypercore` collection. The VM's password is stored in its cloud-init data on the cluster, so use one
made for this VM. No HyperCore login is placed in the VM.

# Install media

`load_media.yml` loads the listed ISOs into the cluster, checking each against its checksum. It adds what is missing and never
replaces or deletes a finished ISO. Taking an entry off the list does not remove it from the cluster. Same `hc_nodes`, plus:

```yaml
media:
  - name: debian-13.8.0-amd64-netinst.iso
    url: https://cdimage.debian.org/cdimage/release/13.8.0/amd64/iso-cd/debian-13.8.0-amd64-netinst.iso
    sha256: 3770c7a54890f7574a68a8b402e553806a81d6bccfb379554caad3a9a857931e
```

The account needs only Read and Media Management. It needs free disk for the largest ISO, because they are fetched one at a time.
