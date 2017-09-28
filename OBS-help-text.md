# Settings

## Stream

* Stream Type
* Server
* Stream Key

## Output

* Output Mode
  * Simple
    * Streaming
      * Video Bitrate
      * Encoder
      * Audio Bitrate
      * Enable Advanced Encoder Settings
      * Enforce streaming service bitrate limits
      * Encoder Preset
    * Recording
      * Recording Path
      * Recording Quality
      * Recording Format
      * Encoder
      * Custom Muxer Settings
    * Replay Buffer
      * Maximum Replay Time (Seconds)
      * Maximum Memory (Megabytes)
      * Tooltip Message (they currently suck)
  * Advanced
    * Skip this cause advanced maybe?

## Audio

* Sample Rate
* Channels
* Desktop Audio Devices
* Mix/Auxiliary Audio Device
* Enable Push-to-mute
* Enable Push-to-talk

## Video

* Base (Canvas) Resolution
* Output (Scaled) Resolution
* Downscale Filter
* Common FPS Values

## Hotkeys (oh god like all of these)

* Start Streaming
* Stop Streaming
* Stop Streaming (discard delay)
* Start Recording
* Stop Recording
* Start Replay Buffer
* Stop Replay Buffer
* Studio Mode
* Transition
* Quick Transition: Cut
* Save Replay
* Show <source>
* Hide <source>
* Switch to scene
* Game Capture
  * Capture foreground window
  * Deactivate capture
* Audio devices and Sources with audio
  * Mute
  * Unmute
  * Push-to-mute
  * Push-to-talk
* Media Sources
  * Restart Media
## Advanced

I'm on the fence about these. On the one hand, users shouldn't be touching these. On the other hand, if we did better explaining what these options do, and warn users that changing them is a bad thing, we could cut down on the number of reported issues due to them doing stupid things here.

* General
  * Process Priority
* Video
  * Renderer
  * Color Format
  * YUV Color Space
  * YUV Color Range
* Audio
  * Audio Monitoring Device (why is this even in advanced? why does this not live on the Audio page?)
* Recording
  * Filename Formatting (again, why is this even in advanced, this is basic functionality that users should have access to)
  * Overwrite if file exists
  * Replay Buffer Filename Prefix
  * Suffix
* Stream Delay
  * Duration
  * Preserve cutoff point (increase delay) when reconnecting
* Automatically Reconnect
  * Retry Delay
  * Maximum Retries
* Network
  * Bind to IP
  * Enable new networking code
  * Low latency mode

