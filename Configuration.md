This section describes how to configure project.

# Init Requirements

I recommend to run those in docker containers
1) Up and running Graphite (https://graphiteapp.org/) with known internet address (IP or routable domain)
2) Up and running Grafana (https://grafana.com/) configured to display data from Graphite from point 1

# Configuration

## Graphite connection

Go to `priv/sys.config` and set `host, `port` (optionally `api_key`) to Graphite you have prepared earlier.
Set `prefix` to whatever you want to have as first part of metric name.

## Configure sensors

Go to `priv/config.erl` and 

### Active sensors

Active sensors are the sensors that trigger themselves with give period.
Currently supported sensors:
* `cpu_temperature`

To add an active sensor go to `active_sensors` tuple, and in the list of sensors add a tuple `{sensor_name, #{repeat_after => 1000}}`, where `sensor_name` is atom the same as module name of you sensor, and second argument is a map with required field `repeat_after`, where value is time in milliseconds. 