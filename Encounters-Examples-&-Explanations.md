I'll add things that come up in user testing here, as I try to explain them.

## 'World Event' emulation
(Copied from Discord)  
To get full-on world event like behavior, you'd do:  

    rebellion: {
        encounterID: 'rebellion',
        chance: 5,
        chained:['whiterunRebellion','riftenRebellion',],
        duration: 0,
        cooldown: 40,
      },
      whiterunRebellion: {
        encounterID: 'whiterunRebellion',
        memoryAdd: {
          memoryText: 'You hear rumors of a rebellion in Whiterun. The citizens of the city are not in agreement with Jarl Yolanda's debauchery and parties. She seems to be partying all the time at the expense of the people's taxes!',
          memoryLocation: "top",
          memoryLingerDuration: 20
        },
        duration: 0,
      },
      riftenRebellion: {
        encounterID: 'riftenRebellion',
        memoryAdd: {
          memoryText: 'You hear rumors of a rebellion in Riften. The citizens are revolting against Jarl Erikur for his negligence towards people's safaty! The Thieves Guild is growing, and people are getting mugged and robbed all the time, and the guards do nothing!',
          memoryLocation: "top",
          memoryLingerDuration: 20
        },
        duration: 0,
      }

## Weighted Lists
(Copied from Discord)  
And if you really wanna have the weird 2% chances, you could use a weighted list for chained in `rebellion`: `chained:[['whiterunRebellion', 2],['riftenRebellion', 4],['', 100]]` That's a bit cryptic, I know, but it was the first thing that came to mind for me. It reads like this:  
- Script 'rolls a hundred-sided die', then looks through the list from the start, picking the first item that has a number above the rolled one.  
- Let's say the random number 'rolled' is 3, for sake of explanation.  
- First item in the list is `['whiterunRebellion', 2]`, and 2 is below 3, so the script moves to the next.  
- Second item is `['riftenRebellion', 4]`, and 4 is greater than 3, so the script picks that item.  
- Then it will chain into `riftenRebellion`.  
- Now, if the random number would have been larger than 4, let's say 50, the script would have picked the last list item (since it can't 'roll higher than 100'), and then chain into ... `''`, which is no encounter, so it'll not chain into anything.  

**Note:** That you can chain into `''` is more of a safety measure/byproduct of 'cover all cases'-framework-programming, and while it works, I'd discourage from doing it, as it messes up stuff that is otherwise straight-forward. On the other hand, I don't want to hardcode stuff, to allow people to use it however they want - and if they want to build confusing encounter stuff, I'm not gonna stop them...

## Chaining into `''`
(Copied from Discord)  
The purpose of being able to chain into `''` is to a) make the script robust (if it happens, you don't get an error - it just clears the current encounter instead) and b) so people don't need to make wonky `nothingHappens` encounters or the like.  
However: Chaining into `''` = ending `currentEncounter`. And if you make a `chained` with only that, you might as well just leave it out, as that has the same effect.

## Follow-up encounters and 'global consideration'
(Copied from Discord)  
First of all: There is only one `currentEncounter` (or none). That's a fundamental thing for the framework to allow straight-forward processing.  
However, `duration:0` and branches allow for multiple updates replacing `currentEncounter` within a single action, but that's where flow control in the form of `chained` and branches/`branchChained` comes into play. Current architecture somewhat limits this, though, and no more than one setting and one resetting of `currentEncounter` per action occurs (usually - this thing has seen very little testing, so more might be possible with some untested encounterDef value combos...) Effectively, there is no global consideration for an action if there is already a `currentEncounter`. (This is exemplified by the `dance` example encounter having precedence over `goblinAttackInit` in `encounterDB`, effectively preventing being attacked when "> You dance and enter a cave.")

Secondly: The follow-up encounters have no `chance`. This means that they literally have no chance .... to become current 'on their own'.  
No `chance` = No chance of global selection. No way around this, since even if they had `triggers`, they'd still have no `chance` to become current when triggered. Having no `chance` effectively makes them chain-only encounters.  
Yes, this is "implicit assignment", but I'm not making this for the programming crowd - rather the opposite.