### Docker?
Docker is a tool that allows you to containerize applications. Containerizing means grouping an application and everything it needs to work (like code, libraries, and configurations) into a "box" called a container. To create a container, you first use an image, which is like a template that contains all these elements. A container is a running copy of this image, providing an isolated environment to run the application. This means each container works independently and without affecting others, making it ideal for keeping applications secure and organized.

### What is a Dockerfile?
A Dockerfile is a file that contains the instructions needed to create a new Docker image.

Some of the configurations we can specify are:

* **FROM**:
This instruction sets the base image on which the new image will be built; in this case, we use Python.

* **WORKDIR**:
Defines the working directory where the following instructions in the Dockerfile will be executed.

* **COPY**:
Allows copying files and directories from the host's file system to the file system of the Docker image we are creating. In this case, we copy all the contents of the `app` folder to a directory with the same name inside the image.

* **RUN**:
This instruction executes commands during the image build, allowing us to install the necessary dependencies for our application.

* **EXPOSE**:
Indicates that the container will listen on the specified port.

* **CMD**:
Defines the command that will be executed when a container is started from the created image.