### Quick Start

The information on this page has been designed to get the **ewsdocker/debian-pull-tumblr** container built as quickly as possible.  

____  

**Installing ewsdocker/debian-pull-tumblr**  

The following scripts will download the selected **ewsdocker/debian-pull-tumblr** image, create a container, setup and populate the directory structures, create the run-time scripts, and install the application's desktop file(s).  

The _default_ values will install all directories and contents in the **docker host** user's home directory (refer to [Mapping docker host resources to the docker container](https://github.com/ewsdocker/debian-pull-tumblr/wiki/QuickStart#mapping)),  

____  

**ewsdocker/debian-pull-tumblr:9.5.0**  
  
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-pull-tumblr-9.5.0:/root \
               --name=debian-pull-tumblr-9.5.0 \
           ewsdocker/debian-pull-tumblr:9.5.0 lms-setup  

____  
  
**ewsdocker/debian-pull-tumblr:latest**  
  
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -e LMSBUILD_VERSION=latest \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-pull-tumblr-latest:/root \
               --name=debian-pull-tumblr-latest \
           ewsdocker/debian-pull-tumblr:latest lms-setup  

____  

Assuming the values shown above, the following table shows the mapping of the <i>docker host directories</i> to the corresponding <i>container volumes</i>:

<ul>
<table border=1>
 <thead>
  <tr>
   <th>Container Volume</th>
   <th>Docker Host Directory</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td>/userbin</td>
   <td>~/bin</td>
  </tr>
  <tr>
   <td>/usrlocal</td>
   <td>~/.local</td>
  </tr>
  <tr>
   <td>/conf</td>
   <td>~/.config/docker</td>
  </tr>
  <tr>
   <td>/root<br>&nbsp;</td>
   <td>~/.config/docker/debian-pull-tumblr-9.5.0 or<br>
       ~/.config/docker/debian-pull-tumblr-latest
  </tr>
 </tbody>
</table>
</ul>
The following table shows the setting of container value(s):  

<ul>
<table border=1>
 <thead>
  <tr>
   <th width=25%>Container Variable</th>
   <th>Suggested value</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td>LMS_BASE</td>
   <td>set to the same value as /usrlocal<br>&nbsp;&nbsp;(used only for <b>lms-setup</b>)</td>
  </tr>

  <tr>
   <td>LMSBUILD_VERSION</td>
   <td>Required if a re-tagged version is being installed<br><b><u>For Example</u>:</b><br>&nbsp;&nbsp;<b>docker tag ewsdocker/debian-pull-tumblr:9.5.0 ewsdocker/debian-pull-tumblr:latest</b>.<br>Set to the value of the new <b>docker tag</b><br>&nbsp;&nbsp;e.g. - <b>-e LMSBUILD_VERSION=latest</b>.</td>
  </tr>

 </tbody>
</table>
</ul>  

____  

**Running the installed scripts**

After running the above command script, and using the settings indicated, the docker host directories, mapped as shown in the above tables, will be configured as follows:

+ the executable scripts have been copied to **~/bin**;  
+ the application desktop file(s) have been copied to **~/.local/share/applications**, and are availablie in any _task bar_ menu;  
+ the associated **debian-pull-tumblr-"version"** execution script(s) (shown below) will be found in **~/.local/bin**, and _should_ be customized with proper local volume names.  

____  

**Execution scripts**  

**ewsdocker/debian-pull-tumblr:9.5.0**
  
    docker run --rm \
               -it \
               -v /etc/localtime:/etc/localtime:ro \
               -v ${HOME}/Pictures:/data \
               -v ${HOME}/.config/docker/debian-pull-tumblr-9.5.0:/root \
               --name=debian-pull-tumblr-9.5.0 \
           ewsdocker/debian-pull-tumblr:9.5.0 lms-tumblr clipart-autumn  

____  

**ewsdocker/debian-pull-tumblr:latest**
  
    docker run --rm \
               -it \
               -v /etc/localtime:/etc/localtime:ro \
               -e LMSBUILD_VERSION=latest \
               -v ${HOME}/Pictures:/data \
               -v ${HOME}/.config/docker/debian-pull-tumblr-latest:/root \
               --name=debian-pull-tumblr-latest \
           ewsdocker/debian-pull-tumblr:latest lms-tumblr clipart-autumn  

____  

<a name="mapping"></a>  

**Mapping docker host resources to the docker container**  

The following is a list of exposed volumes and the intended use.  

Be aware that any **Docker host directory** or **Docker volume** can be mapped to an arbitrary **Docker container directory** in the **docker run** command... this can have disasterous results if mapping overlays a container system directory.  

If a listed **Docker container** volume is not provided, it will default to an internal **Docker container** directory, and will not be persisted between <b>docker run</b> commands.  

<ul>
<table border=1>
 <tbody>
  <tr>
    <td><b>/data</b></td>
    <td>
      Maps the <b>/data</b> directory on the docker <i>container</i> to the user-defined <b>Pictures</b> directory on the docker <i>host</i>.
    </td>
  </tr>
  <tr>
    <td colspan=2>
      For example,
      <br><br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>-v ${HOME}/Pictures:/data</b>
      <br><br>
      will map the <b>/data</b> directory on the docker <i>container</i> to the user's <b>~/Pictures</b> directory on the docker <i>host</i>.
    </td>
  </tr>
  <tr><td colspan=2>&nbsp;</td></tr>
  <tr>
    <td ><b>/userbin</b></td>
    <td>
      Maps the <b>/userbin</b> directory on the docker <i>container</i> to the user's <b>~/bin</b> directory on the docker <i>host</i>.
    </td>
  </tr>
  <tr>
    <td colspan=2>
      For example,
      <br><br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>-v ${HOME}/bin:/userbin</b>
      <br><br>
      will map the <b>/userbin</b> directory on the docker <i>container</i> to the user's <b>~/bin</b> directory on the docker <i>host</i>.
    </td>
  </tr>
 </tbody>
</table>  
</ul>  

____  

**Options**

 All options are _CASE_ sensitive and, of course, _OPTIONAL_, unless otherwise indicated.

There are 3 types of command-line options:
  - Docker run-time options (or flags)
  - Mount-point (or Volume) Options
  - Environment Options

---------------------
**Docker Options**

<ul>
<table width="100%" border=1>
 <tr>
  <td width="35%">&nbsp;<br><b>-e Set Environment Variable</b><br>&nbsp;</td>
  <td width="65%">Sets the value of a (container) environment variable.</td>
 </tr>
 <tr>
  <td colspan=2>
  For example,  
  <br>
  <ul>
    -e LMSOPT_QUIET=1  
  </ul>  
  </td>
 </tr>
</table>
</ul>  

<ul>
<table width="100%" border=1>
 <tr>
  <td width="35%"><b>-v Volume mount-point</b></td>
  <td width="65%">Mounts an external (docker host) directory to an internal (container) directory.  Any changes to the internal directory are recorded in the external directory.</td>
 </tr>
 <tr>
  <td colspan=2>
  For example,  
  <br>
  <ul>
    -v ${HOME}/tumblr/target:/tumblr-target
  </ul>  
  </td>
 </tr>
</table>
</ul>

<ul>
<table width="100%" border=1>
 <tr>
  <td width="35%">&nbsp;<br><b>--name Set container name</b><br>&nbsp;</td>
  <td width="65%">Creates a name to reference the container by.</td>
 </tr>
 <tr>
  <td colspan=2>
  For example,  
  <br>
  <ul>
    --name=tumblr   
  </ul>  
  </td>
 </tr>
</table>
</ul>  

____

**Volume (Mount-Point) Options**

  #### /tumblr-lists  (required)  
Maps the _internal_ **/tumblr-lists** path name to the _external_ (docker host) folder where catalog files, such as **sample** in the examples above, are located.  For example,  

    -v ${home}/tumblr/lists:/tumblr-lists  
   
**Note** - if the **/tumblr-lists** mountpoint is not provided, only single-file downloads will be allowed, unless the catalog file(s) are deposited in the container's **/tumbler-lists** folder using the **shell** mode of **tumblr**.  However, files in **/tumblr-lists** will **NOT BE SAVED** if the container is deleted (so don't use the --rm option)!
____  
  #### /tumblr-target  (optional)  
Maps the _internal_ **/tumblr_target** path to the _external_ (docker host) folder to store the downloaded images.  For example,  

    -v ${home}/tumblr/new:/tumblr-target  
   
***Note** - if the **/tumblr-target** mountpoint is not provided, downloaded images will be stored in the _internal directory_ with the same name.  In this event, files in **/tumblr-target** will **NOT BE SAVED** if the container is deleted (so don't use the --rm option)!

____  
 #### Timezone
Using the same timezone setting as the _docker host_ keeps the creation time for files created by **tumblr** and accessed under the _docker host_ sane.  The easiest way to synchronize the container's time to the docker host's time is to pass the host's _localtime_ settings to the container as a mounted volume:

    -v /etc/localhost:/etc/localhost:ro

---------------------
### Environment
 #### TUMBLR_CAT  (optional)
Set to the name of the **tumblr** blog or catalog to download.  **NOTE:** This setting will be ignored if a blog name or catalog is provided on the command line.  

    -e TUMBLR_CAT=wallpaperblog  

 #### LMSOPT_QUIET  
Normally set to **0**. Set this variable to **non-zero** to disable all **tumblr** console output (except for un-recoverable errors).  

    -e LMSOPT_QUIET=1  

---------------------
### Aborting a Download

Pressing a **CTRL-C** during a download will generate the following output  

    *** Init system aborted.  

---------------------
### Exiting the Interactive Shell

The interactive shell may be exited by entering **exit** at the _bash_ prompt, or running the following command from the docker host running the container  

    docker stop tumblr   

The following messages will be output:  

    exit
    Shut down

____  

**Persistence**  

In order to persist the Eclipse application state, a location on the docker _host_ must be provided to store the necessary information.  This can be accomplished with the following volume option in the run command:

    -v ${HOME}/.config/docker/debian-pull-tumblr-"version":/root  

Since the information is stored in the docker _container_ **/root** directory, this statement maps the user's **~/.config/docker/debian-pull-tumblr-"version"** docker _host_ directory to the **/root** directory in the docker _container_.  
____  

**Timestamps**  

It is important to keep the time and date on docker _host_ files that have been created and/or modified by the docker _containter_ synchronized with the docker _host_'s settings. This can be accomplished as follows:

    -v /etc/localtime:/etc/localtime:ro  

____  

[Home&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-pull-tumblr/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Examples](https://github.com/ewsdocker/debian-pull-tumblr/wiki/Examples)  
