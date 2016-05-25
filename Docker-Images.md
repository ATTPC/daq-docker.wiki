The system is broken into the following Docker images:

# attpc/narval
This contains the main processes for Narval. These include:
* `po_cos_naming` - the PolyORB naming service.
* `narval_naming_service` - I'm not sure what this does, but it needs to be running.
* `aws_shell` - Provides an HTTP interface to the Narval system.
* `sshd` - Narval talks to itself through SSH, so this must be running.
* `sub_system_coordinator` - This is started when you click "Init" in the GUI. It appears to be responsible for running the actors.

Additionally, this image can be used to make the worker containers to run the actors. Just substitute a dummy `CMD` to start `sshd` and wait forever.

## Port mappings
- 2809 - `po_cos_naming`
- 6080 - `aws_shell`
- 22 - `sshd`
- 46005 (?) - connection from CoBo to actor?

## Filesystems
- Narval config (`.narval`) directory
- Experiment config directory

# attpc/rcc
This runs the Run Control Core server. It hosts a Java process.

## Port mappings
- 6911 - the RCC server
- 6913 - alarms (?)

## Filesystems
- Experiment config directory
- ECC configs directory

# attpc/rclog
This collects the logs from all of the DAQ components. It's another Java process.

## Port mappings
- 6913 - the RCLOG server

## Filesystems
- Experiment config directory