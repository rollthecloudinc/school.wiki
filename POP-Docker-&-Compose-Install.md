If you're using Pop!_OS (a Linux distribution based on Ubuntu), you can install Docker by following these steps. Pop!_OS is very similar to Ubuntu, so the process is essentially the same.
Step 1: Update Your System

Ensure your system is up to date before installing Docker.

sudo apt update && sudo apt upgrade -y

Step 2: Install Required Prerequisites

Install the necessary packages for Docker installation.

sudo apt install -y apt-transport-https ca-certificates curl software-properties-common

Step 3: Add the Docker GPG Key

Add Docker's official GPG key to your system.

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

Step 4: Add the Docker Repository

Add the Docker APT repository to your system.

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

    Note:
    $(lsb_release -cs)
    resolves to the codename of your Pop!_OS release (e.g.,
    focal
    for Pop!_OS 20.04).

Step 5: Install Docker

    Update the package list:

    sudo apt update

    Install Docker:

    sudo apt install -y docker-ce docker-ce-cli containerd.io

Step 6: Verify Docker Installation

Check if Docker was installed successfully:

docker --version

You should see the Docker version, like:

Docker version 20.10.24, build 12345

Step 7: Start and Enable Docker

Start the Docker service and enable it to run on system boot:

sudo systemctl start docker
sudo systemctl enable docker

Step 8: Add Your User to the Docker Group

By default, Docker commands require
sudo
. To run Docker as your non-root user:

    Add your user to the
    docker
    group:

    sudo usermod -aG docker $USER

    Log out and log back in (or restart your session) for the group change to take effect.

To test if this worked, run the following command without
sudo
:

docker run hello-world

This should download and run a test Docker container, displaying a success message.
Step 9: (Optional) Install
docker-compose

If you also need Docker Compose, you can install it:

sudo apt install -y docker-compose

Check the version:

docker-compose --version
