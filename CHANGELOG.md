# Changelog

## [5.4.0] - 2026-11-27

### Fixed

-POSIX macro detection

## [5.3.0] - 2026-11-26

### ADD:

-alarmOneshot() to arm a one-shot alarm cue.

---
## [5.2.0] - 2026-07-28

### ADD:

-Single alarm function

### FIX:

-POSIX support years and wDay offset



---

## [5.1.0] - 2026-07-03


### ADD:

-POSIX time lib support
-make linked list sorted for fast handling

### FIX:
- Reset second on rearm 
- Add non-set guard on  reset

---

##  [5.0.0] - 2022/03/07

### ADD:

  - Change callback from void* to template: argument support void*, functor and lambda with capture
  - Change weektype for individual days enable function
  - Days selection are made with Time.h timeDayOfWeek_t
  - Setup function have been split and change for WeeklyAlarm&, so the can be call daisy chain
  - General API have been refactor

### REMOVE:
  - Control by string have been removed
  - ArduinoJson dependency have been remove only an build-in JSON getAlarm remain

---