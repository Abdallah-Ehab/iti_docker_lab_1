# iti docker lab 1
# Abdallah Ehab Wageeh


## what is the difference between CMD and Entry point

1. cmd : specifies the command that should run on start and can be overridden using the docker run (image) (command)
2. entry point : specifies the command that shound run on start and can't be overridden

`from what I understand the semantic meaning is different entry point is harder than cmd`

## what is the diffrerene be copy and add

1. copy : just copies the files from host to container
2. add : copies the files from host to container but can copy urls and extract tar files


## Run the container hello-world

![alt text](imgs/image.png)

## check the container status

![alt text](imgs/image-1.png)

**the status of the container is Exited**


## start the stopped container
`container id is 23e`

![alt text](imgs/image-2.png)

`it didn't start althought the command is right this is because the container exits when the program finishes and hello world's program is just an echo statemet`

![alt text](imgs/image-3.png)


## remove the container

![alt text](imgs/image-4.png)


## remove the image hello-world
![alt text](imgs/image-5.png)


**PROBLEM 2**


## run the container centos or ubunto

`in interactive mode using bash shell`
![alt text](imgs/image-6.png)


## echo docker

![alt text](imgs/image-7.png)


## touch the file hello-docker

![alt text](imgs/image-8.png)


## stop the container
![alt text](imgs/image-9.png)

## remove the the container

![alt text](imgs/image-10.png)

`of course the container with all it's files are removed so the hello-docker file is also deleted`

## remove all the stopped containers

![alt text](imgs/image-11.png)

**problem 3**

## run the container mysql in the background with env variables enabled

![alt text](imgs/image-12.png)

![alt text](imgs/image-13.png)


## run the container nginx

![alt text](imgs/image-14.png)

`I will run it in interactive mode though`

![alt text](imgs/image-15.png)

`port 80 is already used by apache2`
![alt text](imgs/image-16.png)

`kill apache 2 `

![alt text](imgs/image-17.png)

## the nginx hello world screen

`localhost:80`
![alt text](imgs/image-18.png)

## make a static html file
![alt text](imgs/image-19.png)

## localhost:80
![alt text](imgs/image-20.png)

## commit the container with name IMAGE_NAME

![alt text](imgs/image-21.png)
`lessons learned the image name must be lowercase`

## build the container and run it

![alt text](imgs/image copy.png)

## push the image to dockerhub
![alt text](image.png)