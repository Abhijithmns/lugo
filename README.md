# lugo

## 1. Setup 

### Generate `vmlinux.h`:
 ```
 bpftool btf dump file /sys/kernel/btf/vmlinux format c > bpf/vmlinux.h
 ```
