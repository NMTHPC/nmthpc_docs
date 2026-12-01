# ParaView

This guide covers using ParaView for visualizing and analyzing large scientific datasets on the NMTHPC cluster. ParaView runs in client-server mode: the ParaView GUI (client) runs on your local computer, while the ParaView server (`pvserver`) runs on an NMTHPC compute node, where it loads the data, runs filters, and renders images. This lets you explore large simulation output without downloading it.

```{warning}
The ParaView version on your local computer **must exactly match** the ParaView version on NMTHPC (**6.1.0**). Mismatched versions will fail to connect.
```

## How It Works

You start `pvserver` on a compute node with a Slurm job. Compute nodes are on a private network, so the ParaView GUI reaches them through an SSH tunnel to the login node:

```text
ParaView GUI  ->  localhost:11111  ->  SSH tunnel  ->  login node  ->  <NODE>:<PORT> (pvserver)
```

`localhost:11111` means port 11111 on your own computer. The tunnel forwards it to the compute node and port that your job reports, so the ParaView GUI settings never change; only the tunnel command does.

## Before You Start

You will need:

- An NMTHPC account and SSH access from a terminal (PowerShell on Windows, Terminal on macOS/Linux).
- The ParaView **6.1.0** client installed on your local computer from the [ParaView download page](https://www.paraview.org/download/).
- Data on the cluster to open, such as ASPECT output.

```{note}
Select version 6.1.0 on the download page, not the latest release.
```

## Loading ParaView

```bash
$ module avail external/paraview
$ module load external/paraview/6.1.0
```

**Verify installation**:
```bash
$ which pvserver
```

This command displays the location of the `pvserver` executable. If ParaView is loaded successfully, it should return the path to the executable.

## Starting the ParaView Server

```{warning}
Do not run `pvserver` on the login node. Always start it on a compute node through a Slurm job.
```

### Create a Working Directory

Connect to the NMTHPC cluster via SSH and create a directory for your ParaView jobs:

```bash
$ ssh username@nmthpc.id.nmt.edu
$ mkdir -p ~/paraview && cd ~/paraview
```

### Create the Job Script

Create a job script named `pvserver.sh`:

```bash
$ vim pvserver.sh
```

```{tip}
In vim, type `:set paste` and press Enter, press `i` to start typing, paste the script, press `Esc`, then type `:wq` and press Enter to save. (`:q!` quits without saving.)
```

```bash
#!/bin/bash
#SBATCH --job-name=pvserver
#SBATCH --partition=cpu.std
#SBATCH --nodes=1
#SBATCH --ntasks=16
#SBATCH --mem=64G
#SBATCH --time=02:00:00
#SBATCH --output=pvserver_%j.out

module purge
module load external/paraview/6.1.0

PORT=$((11000 + RANDOM % 1000))
echo "NODE=$(hostname -s) PORT=$PORT"

mpiexec -n $SLURM_NTASKS pvserver --server-port=$PORT
```

This script does the following:

| Line | Purpose |
|------|---------|
| `#SBATCH ...` | Requests 1 node, 16 tasks, 64 GB of memory, and up to 2 hours. The log is written to `pvserver_<jobid>.out`. |
| `module purge` | Unloads other modules. |
| `module load ...` | Loads ParaView 6.1.0, matching the client version. |
| `PORT=...` | Picks a random port (11000–11999) so users on the same node do not collide. |
| `echo ...` | Writes the node name and port to the log. You need both for the SSH tunnel. |
| `mpiexec ... pvserver` | Starts 16 parallel `pvserver` processes. They wait for the GUI and exit when you disconnect, which ends the job. |

```{note}
Do not load an Open MPI module. ParaView ships with its own MPI.
```

### Submit the Job

```bash
$ sbatch pvserver.sh
```

You should receive output similar to:

```text
Submitted batch job <job_id>
```

Check the job status and wait until the `ST` column shows `R` (running):

```bash
$ squeue -u $USER
```

Display the node and port from the job log:

```bash
$ cat pvserver_<job_id>.out
```

You should see output similar to:

```text
NODE=nmthpc-node13 PORT=11427
```

Write down the `NODE` and `PORT` values.

## Connecting the ParaView Client

### Open an SSH Tunnel

Open a new terminal window on your local computer (not the SSH session) and create the tunnel:

```bash
$ ssh -L 11111:<NODE>:<PORT> username@nmthpc.id.nmt.edu
```

For example:

```bash
$ ssh -L 11111:nmthpc-node13:11427 900123456@nmthpc.id.nmt.edu
```

```{note}
Replace:
- `<NODE>` and `<PORT>` with the values from your job log.
- `username` with your NMTHPC username.

Log in and leave this window open. Closing it ends the connection.
```

If the connection hangs with no output, your computer cannot reach the cluster directly (common off campus). Hop through NMT's SSH gateway with `-J`:

```bash
$ ssh -J username@<gateway> -L 11111:<NODE>:<PORT> username@nmthpc.id.nmt.edu
```

```{tip}
SSH shows nothing while you type your password. A `password:` prompt is waiting for input, not loading.
```

### Connect from the ParaView GUI

1. Open ParaView on your local computer.
2. Select **File → Connect → Add Server** and enter:

   | Field | Value |
   |-------|-------|
   | Name | `NMTHPC` |
   | Server Type | `Client / Server` |
   | Host | `localhost` |
   | Port | `11111` |

3. Click **Configure**, set **Startup Type** to `Manual`, and click **Save**. (This is only needed the first time.)
4. Select `NMTHPC` and click **Connect**. The Pipeline Browser should show `cs://localhost:11111`.
5. Select **Edit → Settings → Render View**, click the gear icon to show advanced settings, and set **Remote Render Threshold** to `0` so the cluster does the rendering.

<!-- TODO: add screenshots of the Add Server and Connect dialogs -->

## Example: Visualizing ASPECT Output

<!-- TODO: link to the ASPECT benchmark page once it exists -->

Once connected, **File → Open** browses the NMTHPC filesystem.

1. Browse to your ASPECT output folder.
2. Open `solution.pvd`.
3. Click **Apply** in the Properties panel.

The `solution.pvd` file indexes every time step and every parallel piece, so this single file loads the whole run.

<!-- TODO: add filters/coloring used in the demo and a screenshot of the result -->

## Ending Your Session

1. In ParaView, select **File → Disconnect**. `pvserver` exits and the job ends.
2. On the cluster, confirm that no `pvserver` job remains:
   ```bash
   $ squeue -u $USER
   ```
   If one remains, cancel it:
   ```bash
   $ scancel <job_id>
   ```
3. Close the SSH tunnel window.

## Troubleshooting

| Problem | Fix |
|---------|-----|
| SSH hangs with no output | Use the `-J` gateway hop. Run `ssh -v ...` to see where it stops. |
| Connect fails or times out | Check `NODE` and `PORT` in the job log, and that the tunnel window is still open. |
| "Address already in use" | Another tunnel is using local port 11111. Close it and try again. |
| Version mismatch | Install ParaView 6.1.0 on your local computer to match the cluster. |
| Job stays `PD` (pending) | The partition is busy. Wait, or check `squeue -p cpu.std`. |
| Pasted script is indented like stairs | Quit vim with `:q!`, reopen the file, and type `:set paste` before pressing `i`. |
| Interaction feels laggy | In **Render View** settings, enable image compression (LZ4) and raise **Image Reduction Factor** to 2–4. |

## Additional Resources

- [Official ParaView Documentation](https://docs.paraview.org/)
- [NMTHPC Software Overview](software_overview.md)

## Contact

For questions about ParaView or assistance with running jobs on NMTHPC, contact <hpc@nmthpc.atlassian.net>.