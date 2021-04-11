# Welcome to the SIF wiki!
**Last Updated 4/11/2021**

### What Works
- Simple install script
- Automatic VM failover and migration in host failure scenario.
- SystemD service for starting, stopping and managing SIF Watcher.
- Logging of failover and important events.

### What Doesn't Work
- Live Migration with Disk Caching
VMs with disk caching enabled fail to live migrate back to source host due to virsh limitation. This can be bypassed by passing --unsafe option in sif-failover, however this doesn't seem like good practice. Solution may be to encourage users to set a compatible cache mode or simply require manual/approved migration for VMs with incompatible caching enabled.

### What's Coming Next
- Additional preflight checks in failover scenarios
- Automatic XML dumps
- Manual failover function
- Email Alerting