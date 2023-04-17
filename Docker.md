# Docker on xxxx gpu servers

There are four servers available:

- cs-gpu**1**.xxxx.edu
- cs-gpu**2**.xxxx.edu
- cs-gpu**3**.xxxx.edu
- cs-gpu**4**.xxxx.edu


# Best practice

1- Create a container using the run command or any other docker file. 
And name your container with something you can remember `--name khaled_container `. You can change the name any time later with `docker rename khaled_container NEW_NAME`.

2- Stop your container when the work is done.

3- If you are using jupyter-notebook for training, clear the session or shut down the notebook after training finishes. Otherwise, the data will reside in the GPUs memory.

4- Use the GPUs wisely, here is how to limit your GPU memory usage in Keras:

```
#!python

import tensorflow as tf
from keras.backend.tensorflow_backend import set_session
config = tf.ConfigProto()
config.gpu_options.per_process_gpu_memory_fraction = 0.3
set_session(tf.Session(config=config))
```


# Creating a Docker container from the Docker image hub

- Run this line of code after logging in:

`docker run --runtime=nvidia -it -p 8080:8080 --name khaled_container -v ~/workspace/ipython:/root/ipython ufoym/deepo:all-jupyter-py36 jupyter notebook --no-browser --ip=0.0.0.0 --allow-root --NotebookApp.token= --notebook-dir='/root/ipython' --port=8080`

- With **TensorBoard**, add `-p 0.0.0.0:16006:16006`:

`docker --runtime=nvidia run -it -p 8080:8080 -p 0.0.0.0:16006:16006 --name khaled_container -v ~/workspace/ipython:/root/ipython ufoym/deepo:all-jupyter-py36 jupyter notebook --no-browser --ip=0.0.0.0 --allow-root --NotebookApp.token= --notebook-dir='/root/ipython' --port=8080`

Breaking down the command:

1. `docker run --runtime=nvidia -it ufoym/deepo:all-jupyter-py36 --name khaled_container` : does the following:

    - Pull the image `ufoym/deepo:all-jupyter-py36` from the hub.

    - Build the image from the Dockerfile.

    - Create a new container called `khaled_container`.

    - Start the container.

2. `-p 8080:8080`: Forward the http traffic from the docker image to the server. 
This is will open port 8080 on the server for **jupyter notebook** to be accessible from labtop later.

3. `-p 0.0.0.0:16006:16006`: Forward the http traffic from the docker image to the server. 
This is will open port 16006 on the server for **TensorBoard** to be accessible from labtop later.

4. `-v ~/workspace/ipython:/root/ipython`: Mount the image directory `/root/ipython` 
to the server directory `~/workspace/ipython`. Any file written on the image directory will be available on the server even when the docker image stopped. All of files will be saved in the local directory `~/workspace/iphython`.

5. `jupyter notebook --no-browser`: Start **jupyter notebook** without browser.


# Starting and stopping your Docker container

`docker start container_name`

`docker stop container_name`

`docker restart container_name`

# Running commands on the container

- `docker exec container_name CMD`

- `docker exec container_name "CMD1 && CMD2"`: Running two commands.

- `docker exec container_name sh -c "CMD1 && CMD2"`.

- `docker exec container_name /bin/bash`: get a bash shell.

- `docker exec container_name python train.py`: train...

Options:

```
#!shell

  -d, --detach               Detached mode: run command in the background
  -i, --interactive          Keep STDIN open even if not attached
  -t, --tty                  Allocate a pseudo-TTY
```


- `docker exec -t -d container_name python train.py`: train in the background (-d).

# Connect to your running container from your labtop:

Then, from your desktop/labtop, open a new session and run this command:

`ssh -Y -L 8080:localhost:8080  kalyouse@cs-gpu3.xxxx.edu`

This is will forward the jupyter notebook http traffic to your labtop. 

Notes:

- Make sure you are connecting to the **same** server.

- If someone using the ports 8080 or 16006, change them!

If you like to run TensorBoard on the server, just add `16006:localhost:16006`. The complete command will be:

`ssh -Y -L 16006:localhost:16006 -L 8080:localhost:8080  kalyouse@cs-gpu3.xxxx.edu`

- **TensorBoard** will available on the local machine, here: http://localhost:16006

- **Jupyter notebook** will available on the local machine, here: http://localhost:8080

# Docker useful commands

- `docker container ls --all`: list all available containers.

- `docker image ls --all`: list all available images.

- `docker ps`: list all *running* containers.

- `docker rename container_name NEW_NAME`

- `docker rm container_name`: remove a container.

- `docker rmi image_id` : remove an image.

- `docker stats container_name`: Display a live stream of container(s) resource usage statistics.

- `docker stats -a`: stats for all containers.

- `docker inspect -f "{{.Name}} {{.Config.Cmd}}" $(docker ps -a -q)`: See full command of all containers.

- `docker inspect -f "{{.Name}} {{.Config.Cmd}}" $(docker ps -q)`: See full command of all running containers.

- `docker cp foo.txt mycontainer:/foo.txt`: copy file from the host to a container.

- `docker cp mycontainer:/foo.txt foo.txt`: copy file from a container to the host. 

- `docker top container_name`: find all processes running by a container

# References:

- [ufoym/deepo docker images](https://github.com/ufoym/deepo)

- [Tensorflow on Docker](https://www.tensorflow.org/install/docker)
