# Turn mechanics

All mechanics relating to turn/speed/character order goes here


## Calculating turn

simplified version of calculating turn order/target AV. Rather than keeping track of the CurrentAV for each target, you keep track of their Gauge (or ActionGauge). Separates out where you need to account for their speed stat which makes it a bit cleaner (and less division so cheaper to compute)

```
At start of combat, for all targets (characters + enemies) have set gauge = 10,000 (base gauge)

Target performs their turn at 0 gauge (+ top of the order in case of tie?)

After turn, target's gauge gets reset to 10,000 (base gauge)

Important stats/data per target:
- gauge
- speed
- base speed

Target's Current AV = gauge / speed

Ways speed and gauge can be modified:

(speed modified same as stats in gensin)
speed = base_speed * (1+speed%) + flat_speed

Delay,    new_gauge = current_gauge + 10,000 * delay (percentage)
Advance,  new_gauge = current_gauge - 10,000 * advance (percentage)


SubtractAV (IE: another target takes turn):
    new_gauge = current_gauge - speed * av_decrease

AddAV (adding for posterity but nothing does this atm? Could see a character/debuff like this in future though):
    new_gauge = current_gauge + speed  * av_increase
```