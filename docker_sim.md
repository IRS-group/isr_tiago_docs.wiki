To easily run our simulation, you can use Docker. We have prepared a docker image that allows you to run the simulation without installing all PAL packages.

1. **Install Docker**

To install Docker please follow this [link](https://docs.docker.com/get-docker/). To find out more on ROS + Docker you can check this [link](http://wiki.ros.org/docker/Tutorials/Docker).

You might want to learn how to operate with docker. Commands that are useful are, for example:

```
docker pull <image>                             # pull images from the docker hub in the internet
docker run -it <image>                          # start a docker image
docker ps -al                                   # check images that are running
docker exec -it <name_of_image> bash            # open a new terminal for a certain image
```

2. **Pull the required images**