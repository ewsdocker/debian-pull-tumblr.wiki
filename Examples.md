**Examples**  

____  

Assumptions:  
  - _user-name_ is the name of the docker container user (the person who started the container);  
  - the **tumblr** folder is located in the user's home _Pictures_ folder (~/Pictures);  
  - the **tumblr** folder contains 3 sub-folders:  
    - _tumblr-sites_ - Single blog downloads;  
    - _tumblr-catalogs_ - Groups of blogs; and  
    - _tumblr-lists_ - files containing lists of blogs to download;  
  - in step **2** (below), the contents can be any **tumblr** blog name(s);  the names shown were chosen at random.  

____  

**1. Make a sub-directory in your home directory (_~/user-name_):** 

    mkdir -p ${HOME}/Pictures/{tumblr-sites,tumblr-catalogs,tumblr-lists}  
  
**2. Create a sample catalog file.**  

Add the following lines to a file named _~/Pictues/tumblr-lists/sample_ :  

    breathtakinglandscapes
    wallpaperblog  

**3. Run the following to test the command-line setup:**  

    docker run --rm \
               -it \
               -v /etc/localtime:/etc/localtime:ro \
               -v ${HOME}/Pictures:/data \
               --name=debian-pull-tumblr-9.5.0 \
           ewsdocker/debian-pull-tumblr:9.5.0 lms-tumblr sample  

**4. Check operation:**  

The contents of _${HOME}/Pictures/tumblr-catalogs_ will contain 2 sub-directories named _breathtakinglandscapes_ and _wallpaperblog_, each containing the image contents of the respective tumblr blogs.  

**5. Run the following to test environment-variable (env) mode:**  

Create a new sample file, or just remove the downloaded catalogs, for the next test:

    rm -R ${HOME}/Pictures/tumblr-catalogs/*.*  

Then run the following:  

    docker run --rm \
               -it \
               -v /etc/localtime:/etc/localtime:ro \
               -v ${HOME}/Pictures:/data \
               -e TUMBLR_CAT=sample \
               --name=debian-pull-tumblr-9.5.0 \
           ewsdocker/debian-pull-tumblr:9.5.0 lms-tumblr  

The output should be similar to the first test.

**6. Run the following to test _script_ mode:**  

Once again, create a new sample file, or just remove the downloaded catalogs, for the next test:

    rm -R ${HOME}/Pictures/tumblr-catalogs/*.*  

Then run the following:  

    docker run --rm \
               -it \
               -v /etc/localtime:/etc/localtime:ro \
               -v ${HOME}/Pictures:/data \
               --name=debian-pull-tumblr-9.5.0 \
            ewsdocker/debian-pull-tumblr:9.5.0 /bin/bash  

When the **#** prompt appears, enter the following command  

    lms-tumblr sample  

After the program exits, exit the container by entering the following:  

    exit  

____  

[QuickStart&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-pull-tumblr/wiki/QuickStart)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Bleeding-edge Testing](https://github.com/ewsdocker/debian-pull-tumblr/wiki/EdgeTesting)  
