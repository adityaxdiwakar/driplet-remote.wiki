# Welcome to Driplet

1. Create an account from [https://driplet.cf](https://driplet.cf).
2. Follow the install guide documented [here](https://github.com/driplet/remote#usage) to get your remote up and running.
3. Add services to your account as you wished.

## Examples

### Nginx Configuration


| Field  | Command  | Description |
|---|---|---|
| ``start_commad`` | ``systemctl start nginx``   | Starts nginx using systemctl   |
|  ``stop_command`` | ``systemctl stop nginx``   | Stops nginx using systemctl   | 
| ``restart_command`` | ``systemctl restart nginx``  | Restarts nginx using systemctl   | 
| ``status_command`` | ``sytemctl status nginx`` | Used to view status (internal use) |
| ``log_command`` | ``tail -f /var/log/nginx/access.log`` | Used to get a stream of Nginx logs as they appear |

In this example, ``tail -f`` watches the end of the ``access.log`` for new lines as they appear, this means you can monitor access logs using Driplet.

Keep in mind, the ``log_command`` field must be a stream (followed), this cannot simply be a command that outputs, it must build a stream.

### SSH Configuration

| Field  | Command  | Description |
|---|----|---|
| ``start_commad`` | ``systemctl start ssh``   | Starts ssh using systemctl   |
|  ``stop_command`` | ``systemctl stop ssh``   | Stops ssh using systemctl   | 
| ``restart_command`` | ``systemctl restart ssh``  | Restarts ssh using systemctl   | 
| ``status_command`` | ``sytemctl status ssh`` | Used to view status (internal use) |
| ``log_command`` | ``journalctl -u ssh -f`` | Used to get a stream of SSH logs as they appear |

The above configuration is quite common, you can use ``journalctl`` to build a ``followed (-f)`` stream of log commands that come from the ``unit (-u)`` named ``ssh``.