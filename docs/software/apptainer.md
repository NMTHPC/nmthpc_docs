# Apptainer 

Containerization software such as Apptainer (formerly Singularity) allows us to use software that may require very specific versions of libraries that may not be available on NMTHPC or conflict with libraries needed for other applications. Containers bundle libraries, runtimes, system tools, binaries, configuration files, and settings. Doing so ensures that the container allows results to be both portable and reproducible since the container can be run on any device which has Apptainer on it.

## Loading Apptainer

```
module load apptainer
```

## Initial Setup

Before we use Apptainer, it is best to first set up an area for us to download our container images, for which Apptainer uses `.sif` files.

```
mkdir -p "$HOME/containers"
```

## Uploading a Container Image

Due to current NMTHPC user permissions, the `.sif` file must be uploaded to the cluster or installed with the help of an NMTHPC admin, rather than pulling the container image directly to the cluster. To do so, first install Apptainer on a Linux device/system. Then pull the image making `<image-name>` the name we would like the `.sif` file to be called:

```
apptainer pull <image-name>.sif <container-registry>://<repository-name>

```

Then we must upload the file to NMTHPC. Please note that we must be on campus or using the NMT Academic VPN for the below command to work:

```
scp <image-name>.sif <username>@nmthpc.id.nmt.edu:containers/
```

## Running the Image as a Container

Once we have uploaded the `.sif` file to NMTHPC we may want to execute the default container program. We can use the code below to do so:

```
apptainer run "$HOME/containers/<image-name>.sif"
```

To execute specific programs in our container, we can use the `apptainer exec` command, and then specify the program:

```
apptainer exec "$HOME/containers/<image-name>.sif" <program>
```

To launch an interactive shell within the container we can use the command:

```
apptainer shell "$HOME/containers/<image-name>.sif"
```

```{note}
`apptainer shell` creates an interactive terminal within the container, but `apptainer run` and `apptainer exec` do not. `apptainer run` will execute the container's default program, and `apptainer exec` will execute the provided command and return the output. 
```

## Example
### Load Apptainer
```
module load apptainer
```
````{note}
If you haven't yet created a container directory, do so now with:

```
mkdir -p "$HOME/containers"
```
````
### Pull Alpine
For this example we will be installing an image of Alpine on our local Linux system.
```
apptainer pull alpine.sif docker://alpine:3.22
```
Once the `.sif` file has downloaded we will then upload the file to NMTHPC.
```
scp alpine.sif <username>@nmthpc.id.nmt.edu:containers/
```
You should now see the file in your containers directory. Now we will see if we successfully installed the image by using the container. Create a bash script called `alpine.sh`, and then write the following into the file:
```
#!/usr/bin/env bash
#SBATCH --job-name=test_alpine
#SBATCH --partition=cpu.std
#SBATCH --qos=normal
#SBATCH --time=00:05:00
#SBATCH --output=test_alpine_%j.out

module load apptainer
apptainer exec --cleanenv ~/containers/alpine.sif cat /etc/os-release
```

Now we can test our container using the script, so we will submit a job:
```
sbatch alpine.sh
```
````{note}
The output file should look like:

```
NAME="Alpine Linux"
ID=alpine
VERSION_ID=3.22.8
PRETTY_NAME="Alpine Linux v3.22"
HOME_URL="https://alpinelinux.org/"
BUG_REPORT_URL="https://gitlab.alpinelinux.org/alpine/aports/-/issues"
```
````
## Accessing Additional Files

By default, only `/home/$USER` is available within a container. Furthermore, a container will also have access to the files in the same folder where it was initialized. 

To bind any additional folders or files to your container, you can utilize the `-B` flag in your Apptainer run, exec, and shell commands:

```
apptainer run -B /source/directory:/target/directory <image-name>.sif
```

Additionally, you can bind directories using the `APPTAINER_BINDPATH` environment variable. Simply export a list of directory pairs you would like to bind to your container:

```
export APPTAINER_BINDPATH=/source/directory1:/target/directory1,\
/source/directory2:/target/directory2
```

Then run, execute, or shell into the container as normal. 

## Additional Resources

Apptainer has a variety of additional features. Some of these include:

- Building your own containers
- Using `--fakeroot` to have near root level permissions within a container
- Using overlays to layer writable storage on top of a read-only image

While Apptainer offers these and many other features, they are beyond the scope of this tutorial. Please see the [Apptainer User Documentation](https://apptainer.org/docs/user/latest/) for more information.

## Questions?

If you would like help with installing a container on NMTHPC, or have questions about Apptainer on NMTHPC, contact [hpc@nmthpc.atlassian.net](mailto:hpc%40nmthpc.atlassian.net).