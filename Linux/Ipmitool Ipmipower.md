
```
#Go to BIOS
	[adm_irfant@hrud3-18-49 ~]$ ipmitool -I lanplus -H -24-1-ipmi -U ipmi -P ipmi chassis bootdev bios
Set Boot Device to bios

#Power Reset
[adm_irfant@hrud3-18-49 ~]$ ipmitool -I lanplus -H hpetabitepve-ipmi -U ipmi -P ipmi chassis power reset
Chassis Power Control: Reset

#BMC Reset
ipmitool -I lanplus -H hpetabitepveipmi -U ipmi -P ipmi  mc reset cold

#Turn on server
ipmipower -u ipmi -p ipmi -h hnod-ipmi -n

#Turn off server
ipmipower -u ipmi -p ipmi -h hnod-ipmi -f

#Server status
ipmipower -u ipmi -p ipmi -h hnod-ipmi -s
```

```
sudo ipmitool sdr type "Power Supply"
```