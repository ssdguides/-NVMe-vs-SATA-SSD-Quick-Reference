# NVMe vs SATA SSD: Quick Reference

NVMe is a protocol; SSD is a device category.

| Feature | SATA SSD | NVMe SSD |
|---|---|---|
| Connection | SATA | PCIe |
| Typical speed | 500–560 MB/s | 3,000–14,000+ MB/s |
| Best for | Older PCs, budget upgrades | Large files, heavy workloads |

## Check your current drive

Windows (PowerShell):
```powershell
Get-PhysicalDisk | Select FriendlyName, BusType
```

Linux:
```bash
lsblk -d -o NAME,TRAN,MODEL
```

## Before you buy
- [ ] Slot supports NVMe, SATA or both
- [ ] Drive length fits (for example 2280)
- [ ] Cooling and heatsink clearance checked
- [ ] Data backed up

Full guide: https://ssdguides.com/nvme-vs-ssd/
