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

Leave out `image.url` and `image.sha256sums` if something else loads the image: the playbook then uses the disk image
`<image.name>.qcow2` already on the cluster, and ends without changes until it is there.
