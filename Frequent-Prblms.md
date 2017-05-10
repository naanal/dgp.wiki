## How to change internal ips of vms ?

`nova interface-detach <instance-name> <old-port-id>` <br/>
`neutron port-delete <old-port-id>` <br/>
`neutron port-create --fixed-ip subnet_id=5c87b4a0-dfd6-483c-afe7-cf3ed7cf917c,ip_address=<new-ip-addr> net04` <br/>
`nova interface-attach --port-id <new-port-id> <instance-name>` <br/>
## To solve Volume issue:
`cinder list | grep -i 'VMname'`<br/>
`nova volume-attach [VMNAME] [Volumeid]`<br/>
`nova volume-detach [VMNAME] [Volumeid]`<br/>





