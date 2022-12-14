(this page is a work in progress)

## Outlet In Use
When enabled, the "Outlet In Use" characteristic will be shown as "Yes" if the device plugged in the Energy Socket is consuming a certain amount of power. You can trigger automations based on this characteristic.
[Learn more about it in the Wiki](https://github.com/jvandenaardweg/homebridge-homewizard-energy-socket/wiki/About-the-Outlet-In-Use-characteristic).

When `outletInUse.isActive = true` the plugin will fetch the current power consumption of the Energy Socket every few seconds and sets the `OutletInUse` characteristic to `Yes` if the active power usage is higher than the `threshold` for the `thresholdDuration` duration. When it falls below the `threshold` for the `thresholdDuration` then `OutletInUse` will be set to `No`.

### Config options

| Command | Description |
| --- | --- |
| `isActive` | Set to `true` to enable setting the `OutletInUse` characteristic. Set to `false` to disable. It defaults to `false`. |
| `threshold` | When the power consumption is higher than this threshold, the "Outlet In Use" characteristic will be shown as "Yes" in the Home app. Otherwise it shows "No". Defaults to 5 watt. |
| `thresholdDuration` | When the power consumption is higher than the threshold for this duration, the "Outlet In Use" characteristic will be shown as "Yes" in the Home app. Otherwise it shows "No". Defaults to 10 seconds. |