```yml
# ServerRestart is a module that automatically shutdowns the server after a period of time. A custom start script, or service like docker is required to automatically start the server again after shutdown.
server_restart:
# Enable/disable automatic server restarts.
  enabled: false
  # The amount of time in seconds to trigger a restart after the server has started.
  restart_time_secs: 158400
  # Defines a restart schedule using a cron expression: https://crontab.guru/
  # If defined, overrides restart_time_secs.
  restart_time_cron: ''
  # The periods at which restart timer warnings are broadcasted to all players.
  restart_warning_secs:
  - 0
  - 60
  - 300
  - 1800
  - 3600
  - 14400
  # The boot message shown to players when the server is restarting.
  boot_message: The server is restarting.
  # The warning message shown to players at each restart_warning_secs period.
  warn_message: The server will restart in <time>.
  # The warning message shown to players when server restart is imminent.
  warn_message_now: The server is restarting now!
toolbox_windows:
# Should the toolbox button be shown to players who have permissions?
  show_toolbox_button: true
  # The position of the toolbox button.
  toolbox_button_position:
    x: 725
    y: 0
  # How the "windows" list should be interpreted. "Whitelist" and "Blacklist" are supported as values. Whitelist indicates that only the windows listed will be available, while Blacklist indicates that all windows are available except the ones listed.
  list_mode: Blacklist
  # The list of windows to use as the whitelist/blacklist. Dependant on list_mode.
  windows: []
```