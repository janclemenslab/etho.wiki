# principle of operation/communication
- remote procedure calls from master via [zerorpc](http://www.zerorpc.io)
- nodes provide services for playback, camera, recording, LED control etc.
- but most importantly, they do not contain data, like sounds to play etc.
- head sets up jobs (by providing parameters and data)m starts/stops and monitors nodes, logs messages, pulls recordings for analysis

# head-node interface
Communication works with these functions:
## `setup`
- passes all parameters and data
- should reset timer `self._time_started = None`

## `start`
- called w/o parameters
- should start timer `self._time_started = time.time()`
- set `self.duration` so output of `progress` makes sense

## `stop`
- called w/o parameters
- should start timer `self._time_started = time.time()`

## `progress`
- if `duration` and `start_time` have been set, `return self._time_elapsed()`

## `is_busy`
- whether system is running or not

## `info`
- custom information (current frame number, song currently playing, etc)

# logging
- ports etc