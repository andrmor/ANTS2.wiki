This mini-HOWTO describes how to have ANTS2 running on your computer inside a Docker container. This is so far the easiest and fastest way to get ANTS2 up and running on either Linux, Mac or Windows. Here I assume that Docker is already installed on the system and the user `antman` has sufficient privileges to run it.

1. Create two folders on your computer to be shared with the ANTS2 container:
   * `/home/antman/ants2/config` - to retain ANTS2 configuration between the sessions.
   * `/home/antman/ants2/data` - to exchange the data between the container and the host system. This folder will be mapped to `/data` in the container. 
1. start the container with the following command: `docker run -it -p 6901:6901 -v /home/antman/ants2/data:/data -v /home/antman/ants2/config:/headless/.config/ants2 vovasolo/ants2-novnc bash` The first time you run this, the image gets downloaded from Docker Hub and unpacked, so it takes a few minutes before it actually runs. The next time the container starts in a few seconds.
1. Open web browser and point it to http://localhost:6901/vnc.html, in the password prompt enter: `vncpassword`
1. A desktop will open in the browser window. Double click the ant icon on the left and enjoy