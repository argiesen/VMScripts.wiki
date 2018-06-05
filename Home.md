### Enable VMware Tools upgrade at power cycle
```
foreach ($v in (Get-VM)) {
	$vm = $v | Get-View
	$vmConfigSpec = New-Object VMware.Vim.VirtualMachineConfigSpec
	$vmConfigSpec.Tools = New-Object VMware.Vim.ToolsConfigInfo
	$vmConfigSpec.Tools.ToolsUpgradePolicy = "UpgradeAtPowerCycle"
	$vm.ReconfigVM($vmConfigSpec)
}
```

### Disable time sync with host
```
foreach ($v in (Get-VM)) {
	$vm = $v | Get-View
	$vmConfigSpec = New-Object VMware.Vim.VirtualMachineConfigSpec
	$vmConfigSpec.Tools = New-Object VMware.Vim.ToolsConfigInfo
	$vmConfigSpec.Tools.syncTimeWithHost = $false
	$vm.ReconfigVM($vmConfigSpec)
}
```
