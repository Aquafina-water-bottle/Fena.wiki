
# Events
## `location.py`
- specifically made to store all the locations of all events
  - all events, spawns, etc. are recorded here
  - the json for the names and prefix prefix is stored
  - the coordinates to select the entire area is normally stored here (if it is an event)

## `floo_event.py`
  - Made to be used with a location so events can be properly initialized
    - Essentially a wrapper class around the Location class so it can interact properly with the floo network
    - They are only created in the main files of the event
    - Multiple command and mcfunction python methods can be used
      - and some are required to be used in the appropriate mcfunction for the event to properly function
      - should be found under template/project/main.fena

# Coordinates
## `coord.py`
## `coord-pyexpander.py`
  - makes the usable coord.py
## `vector.py`
## `vector-pyexpander.py`
## `coords.py`
## `MakeFile`
  - Specifically makes the pyexpander for the coord-pyexpander.py` and vector-pyexpander.py` files

# General utilities
## `dynamic_utilities.py`
## `objective.py`
## `team.py`
## `const_ints.py`
## `prng.py`
## `hash.py`

## `version.txt`
## `version_history.txt`

# Specific events`
## `blockhuntmain.fena`

## `virus/main.fena`
## `virus/base_lib.fena`
## `virus/common_macros.fena`

## `mastermind/main.fena`

## `race/__init__.py`
- Holds all python race objects and any other objects related to it

## `race/checkpoint.fena`
- defines a checkpoint race

## `race/lap.fena`
- defines a lap race

## `race/regular.fena`
- defines a regular race

## `race/common_macros.fena`
- imported by the main.fena file to ensure all macros are defined

## `race/main.fena`
- common final import for checkpoint.fena, lap.fena, and regular.fena

```
