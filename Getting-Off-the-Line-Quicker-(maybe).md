# Getting Off the Line Quicker (maybe)

If you are looking for an advantage, then perhaps you might like to try and tune some values to give yourself a faster launch - but **be careful**.

When a motor spins up, maximum duty cycle is limited to 10% by default before a full synchronized revolution is reached, i.e. 6 sync'ed commutations have commenced. 

This value can be overridden by the DUTY_SPUP build option. The maximum value is 25%. 

It is possible to have even higher DUTY_SPUP values, but it is dangerous, as a stuck rotor will lead to instant motor overheating. 

It's important that increased DUTY_SPUP has much less effect under load. 

When you do this - ask yourself: Why do you want to override DUTY_SPUP? Is it not alright for a motor to sync on moderate power? 

Higher values also degrade smooth spinup most of the time because the motor tends to desync right away and stutters longer. Another option is FREQ_MIN which is 24kHz by default. Setting FREQ_MIN to 48 can help reduce current ripple.

The default acceleration ramp, DUTY_RATE value is 25 (conservative 2.5%/ms) which leads to 100/2.5=***40ms*** from 0% to 100% throttle. This can be easily increased. The maximum value is 100, i.e. 10%/ms.

In a real life situation, a motor with a relatively significant load simply can't reach maximum RPM in just 40ms. Increased acceleration ramping might speed it up a bit, but with a progressively diminishing effect, so care must be taken. On the other hand, too rapid a power increase often leads to desyncs in some bigger motors (not our case). That is why the default value of 2.5%/ms is a conservative as a one size fits all value.

Why and how would you want to override DUTY_RATE? Is it not alright for a motor to reach its maximum RPM in 40ms (with no load)? If it's not, then what time is okay? 30ms, 20ms? Do the calculation and go from there.

[This blog post](https://www.miniquadtestbench.com/brushless-drive-and-esc-basics.html) is a good primer and might provide some more insight.