# Dragon Vein Fix  

**Fixes a vanilla issue where `Condition` checks are ignored for instruction skills with `timing = 23` (a.k.a. Overlap skills).**  
With this patch, the `Condition` field is respected and evaluated at runtime, so the skill only triggers when its condition is satisfied, as intended.  
  
---  

## ✨ What this does  

- Restores **conditional execution** for overlay skills.  
- Leaves all other timings and skill types unchanged.  