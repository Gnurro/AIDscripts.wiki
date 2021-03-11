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