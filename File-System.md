# Overview
Here are the possible locations for mcfunction files.
For any location of these mcfunction files, the output path the expected output.
```
functions (required to hava a functions folder)
L namespace (ego for EdgeGamers)
  L example.mcfunction
  L races
    L example.mcfunction
    L ice_race
       L example.mcfunction
  L any
    L number
      L of
        L subfolders
          L example.mcfunction
```

# EGO's file system
EdgeGamers' 1.12 event server file system is standardized to be the following:
```
functions
L ego
  L specific_event
    L main.mcfunction
    L etc ... (mcfunction files)
    L optional_folders
      L etc ... (more mcfunction files)
    L src
      L main.fena
      L etc ... (additional scripts)
      L lib
        L ... (copy of a library folder, see the Library-Overview wiki page)
  L event_type (eg. `races`)
    L specific_event
      L ... (equivalent to the above specific_event folder
```
In this case, the src folders should be a maximum of two files deep under ego.
Only those files will actually be shown on the event server.

# EGO Repository file system
For the gitlab repository, there are additional utilities in the same cwd as the functions folder.
```
make.py (see Make-Event wiki page)
templates
L TODO

lib
L ... (see the Library-Overview wiki page)

scripts
L get_team_config.py (reads through each event file for their teams_cache.txt file, and concatenates all of them for the bungeetablistplus plugin)
L ... (random scripts to do pretty much anything with)

old_ccu
L ... (Depreciated code containing ccu code from most of our previous events)

functions
L ... (as described above in EGO's file system)
```


