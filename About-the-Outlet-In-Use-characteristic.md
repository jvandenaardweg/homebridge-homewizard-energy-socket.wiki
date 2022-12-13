(page being written, not complete yet, feature not available yet)

> The state of an outlet. The corresponding value is a Boolean which is set to true when the outlet is in use, and false otherwise.
https://developer.apple.com/documentation/homekit/hmcharacteristictypeoutletinuse

In the context of Homekit, an "Outlet" is the accessory type of an Energy Socket. This Outlet accessory usually has 2 states: On or Off. 

This Outlet has another characteristic we can use: OutletInUse.

## Example, real world use case

To explain this I'll use my own real world use case. I have a dual boiler Espresso machine at home, which I turn on when I get out of bed, and automatically turns off at 17:00. However, the espresso machine could go in standby mode, that is, keeping the boilers at a constant 70c instead of 94c. When in "standby" mode, the espresso machine uses about 2.4 watts of power. Compared to 1200+ watts when it's being used or heating up.

With the `OutletInUse` characteristic I can say that when the espresso machine is using about 1200 watts of power, we can mark `OutletInUse` as `Yes`. If it falls below 1200 watts we set `OutletInUse` to `False`. Now our Apple Home knows about this, and we could trigger automations based on the `OutletInUse` state.

**Note:** automations using the `OutletInUse` characteristic currently only works in third-party Home apps, like [Eve for HomeKit](https://apps.apple.com/app/eve-for-homekit/id917695792) or [Controller for HomeKit](https://apps.apple.com/app/controller-for-homekit/id1198176727).