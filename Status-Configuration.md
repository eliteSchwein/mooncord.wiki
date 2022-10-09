```json
"status": {
      "update_interval": 10,
      "use_percent": true,
      "min_interval": 15,
      "gcode_timeout": 600,
      "before": {
          "enable": false,
          "delay": 0,
          "execute": []
      },
      "after": {
          "enable": false,
          "delay": 0,
          "execute": []
      }
},
```
- update_interval: Auto Status Update per Minutes or Percent, default: 10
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