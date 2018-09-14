### Bleeding-edge Testing  

The _bleeding-edge_ development tag **edge** is the next **Docker** tag release(s).  This means that, during its lifetime, the **edge** source will undergo many modifications before it becomes useful.  

For the _very brave_, if an _edge_ tag is available, the following  instructions will download, rename and install the _edge_ version.  

Good luck.  Please remember that just because it is named **9.5.1** does **not** mean that it is no longer bleeding-**edge**. Don't expect it to work.

**ewsdocker/debian-pull-tumblr:edge**  
<ul>

**edge** is the **Docker** tag for the **GitHub** development version, and future **Docker** release tag, **9.5.1**.

    docker pull ewsdocker/debian-pull-tumblr:edge
    docker tag ewsdocker/debian-pull-tumblr:edge ewsdocker/debian-pull-tumblr:9.5.1
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-pull-tumblr-9.5.1:/root \
               --name=debian-pull-tumblr-9.5.1 \
           ewsdocker/debian-pull-tumblr:9.5.1 lms-setup  

optional step (clean up the **docker images**):

    docker rmi ewsdocker/debian-pull-tumblr:edge  

To create and run the container, run **Pull Gallery 9.5.1** from the _Graphics_ category of any desktop menu, or the following should work from the command-line:

    ~/.local/bin/debian-pull-tumblr-9.5.1  

</ul>  


____  

[Examples&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-pull-tumblr/wiki/Examples)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Docker Tags](https://github.com/ewsdocker/debian-pull-tumblr/wiki/DockerTags)  
