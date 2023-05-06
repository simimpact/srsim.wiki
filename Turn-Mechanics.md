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

## Psuedo code

Rough unoptimized psuedo ish code
```go
type target struct {
  id TargetID
  gauge float64
}

type ctrl struct {
  targets []target //maybe should be a linked list here or w/e idk
  statService SomeStatService
}

func (c *ctrl) findTargetPos(id TargetID) {
  for i, v := range c.targets {
    if v.id == id {
      return i
    }
  }
  //???
  panic("wtf")
}

func (c *ctrl) advanceTargetTurn(id TargetID) {
  idx := c.findTargetPos(id)
  //some logic here to move it to the front
}

func (c *ctrl) advanceTargetAVPercent(id TargetID, per float64) {
  idx := c.findTargetPos(id)
  c.targets[idx].gauge -= 10000 * per
}

func (c *ctrl) delayTargetAVPercent(id TargetID, per float64) {
  idx := c.findTargetPos(id)
  c.targets[idx].gauge += 10000 * per
}

func (c *ctrl) whoNextIndex() int {
  idx := -1
  lowest = FLOAT_MAX
  for i, v := range c.targets {
    av := v.gauge / c.statService.Speed(v)
    //< here should only pick up the first lowest av in the list
    if av < lowest {
      lowest = av
      idx = i
    }
  }
  if idx == -1 {
    panic("wtf")
  }
  return idx
}

func (c *ctrl) reduceGaugeWithAV(av float64) {
  for i, v := range c.targets {
    c.targets[i].gauge -= av * c.statService.Speed(v)
  }
}

func (c *ctrl) resetGauge(idx int) {
  c.targets[i].gauge = 10000
}

func (c *ctrl) AdvanceTurn() TargetID {
  nextIdx := c.whoNextIndex()
  c.reduceGaugeWithAV(
    c.targets[nextIdx],
  )
  c.resetGauge(nextIdx)
}
```

Re tied from Cyn

![image](https://user-images.githubusercontent.com/906239/236526465-1d152f91-9b71-43e6-bc53-801de2702b3e.png)
