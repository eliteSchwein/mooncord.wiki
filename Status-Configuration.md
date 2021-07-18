![Status Section](https://img.eliteschw31n.de/PEBE2/vUbiVaxa23.png/raw)
- update_interval: Auto Status Update per Seconds or Percent, default: 10
- use_percent: Use Percent for Auto Status instead of Seconds, default: true
- min_interval: Minimum Interval between Status Messages in Seconds, <br>
     when the last Status Message is not the newest Message in the channel, default: 15
- before/after: triggers a GCode command or a URL before/after a Snapshot in order
     - enable: enable triggers
     - delay: delay between triggers
     - execute: 
             - `gcode:` trigger a GCode Command
             - `website_post:` trigger a Website Post
             - `website:` trigger a Website get