# How to import

Importing existing infra into terraform doesn't create the configuration files for you! (yet...)   According to their web site, there is plans to have terraform build configuration files for you.   In the mean time, you can however import to tfstate to help you build your configuration files manually...

## Requirements
To import an existing esxi guest, you need its vmid.   To get a list of all vmids on your esxi host, ssh to your esxi host and run.
```
vim-cmd vmsvc/getallvms
```

To import an existing resource pool, you need its poolID.  To list all poolIDs, ssh to your esxi host and run.
```
grep -A1 name /etc/vmware/hostd/pools.xml
```

To import an existing virtual disk, you need its full path.   Typically it will be in the format: 
```
/vmfs/volumes/<DiskStore>/<Dir>/<Name>.vmdk
```

## Terraform documentation
* https://www.terraform.io/docs/commands/import.html
* https://www.terraform.io/docs/import/index.html

## Steps to import.
1) Create a "blank" main.tf
```
provider "esxi" {
  esxi_hostname  = "${var.esxi_hostname}"
  esxi_hostport  = "${var.esxi_hostport}"
  esxi_username  = "${var.esxi_username}"
  esxi_password  = "${var.esxi_password}"
}

resource "esxi_resource_pool" "MyPool" {
  # To be imported
}

resource "esxi_guest" "MyVM" {
  # To be imported
}

resource "esxi_virtual_disk" "vdisk1" {
  # To be imported
}
```

2) Import each resource into tfstate
```
$ terraform import esxi_resource_pool.MyPool pool9999
$ terraform import esxi_guest.MyVM 9999
$ terraform import esxi_virtual_disk.vdisk1 /vmfs/volumes/DS_001/MyStorage/MyVM.vmdk
```
3) Show results
```
$ terraform show
```
4) Manually update main.tf with import results.