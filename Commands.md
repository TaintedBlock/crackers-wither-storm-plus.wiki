## Final Fight Cooldown
This command allows you to alter how long it takes for the Wither Storm to return after the Mini Fight. Scoreboard numbers count in ticks. (20 ticks per second).



### _(Final Fight timer can either be extended or shortened)._

v2.2.1 and below: /scoreboard players set @e[tag=Phase8WaitTimer,limit=1] Phase8WaitTimer [number before 5]

v2.2.2+: /scoreboard players set @e[tag=FinalFightCountdown,limit=1] FinalFightCountdown [number before 5]

### _(Final Fight timer will be set to almost instantly bring back the Final Fight Wither Storm)._

/function cwsplus:storm/resummoned/instant_finalfight
