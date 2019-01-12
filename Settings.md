**WARNING, THIS API IS STILL A WIP MEANING ANYTHING HERE CAN CHANGE**
***

# Settings

## Cache
1. CacheServants (bool) This tells the API if to cache servants (true by default)
2. CacheItems (bool) This tells the API if to cache items (true by default)
3. CacheEnemies (bool) This tells the API if to cache enemies (true by default)
4. CacheActiveSkills (bool) This tells the API if to cache active skills (true by default)
5. CacheSkills (bool) This tells the API if to cache skills (true by default)
6. CacheImages (bool) This tells the API if to cache images (true by default)
7. SaveCachedPartsToDisk (bool) This tells the API if to save what is being cached to the user's disk (this will also make the API load the cache that is on the user's disk the first time the API get's called) (false by default)

To change them you need you do:
```cs
FateGrandOrderApi.Settings.<SettingGroup>.<SettingToChange>
```

### Example
If you wanted the API to save the cache onto the user's disk (is not recommended right now as this is still a WIP meaning anything can change breaking what cache is on the user's disk)
```cs
FateGrandOrderApi.Settings.Cache.SaveCachedPartsToDisk = true;
```