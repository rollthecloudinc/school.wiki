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

------------------------------------------------------------------------------------

The error message
docker: permission denied while trying to connect to the Docker daemon socket
indicates that your user does not have permission to access the Docker daemon. This typically happens if your user is not in the
docker
group.
Steps to Fix
1. Add Your User to the
docker
Group

By default, Docker requires root permissions to access its resources. To allow non-root users to use Docker, you need to add your user to the
docker
group.

Run the following command:

sudo usermod -aG docker $USER

    Explanation:

    -aG docker
    : Adds your user to the
    docker
    group.
    $USER
    : References the current user.

2. Log Out and Back In

After adding your user to the
docker
group, you need to log out and log back in for the changes to take effect.

Alternatively, you can restart your session:

newgrp docker

3. Verify Membership in the
docker
Group

Check if your user is now part of the
docker
group:

groups $USER

You should see
docker
listed among your groups.
4. Test Docker Again

Run the following command again (without
sudo
):

docker run hello-world

You should see a success message like:

Hello from Docker!
This message shows that your installation appears to be working correctly.

Troubleshooting

If you still encounter permission issues, check the following:
A. Verify Docker Group Exists

Ensure the
docker
group exists on your system:

grep docker /etc/group

If the group does not exist, create it:

sudo groupadd docker

B. Check Docker Socket Permissions

Verify that the Docker socket (
/var/run/docker.sock
) is owned by the
docker
group:

ls -l /var/run/docker.sock

You should see something like this:

srw-rw---- 1 root docker 0 Oct  1 12:34 /var/run/docker.sock

If the group is not
docker
, update the permissions:

sudo chown root:docker /var/run/docker.sock
sudo chmod 660 /var/run/docker.sock

C. Restart the Docker Service

After making changes to permissions or groups, restart the Docker service:

sudo systemctl restart docker

Let me know if you continue to face issues!
AI-generated content may be incorrect
With sudo hello worldworks but without it perm denied

If
docker run hello-world
works with
sudo
but not without it, this means your user is still not correctly added to the
docker
group or the permissions haven't taken effect yet. Let's go through the steps to fix this issue.
1. Ensure Your User is in the
docker
Group

Run the following command to check if your user is part of the
docker
group:

groups $USER

    If you see
    docker
    in the list of groups, your user is already added to the group.
    If
    docker
    is missing, re-add your user to the group:

    sudo usermod -aG docker $USER

2. Log Out and Back In

After adding your user to the
docker
group, log out of your session and log back in for the changes to take effect. This ensures the group membership is refreshed for your user.

Alternatively, you can apply the group changes immediately for the current session:

newgrp docker

3. Verify Permissions on the Docker Socket

Check the permissions for the Docker socket file (
/var/run/docker.sock
):

ls -l /var/run/docker.sock

You should see something like this:

srw-rw---- 1 root docker 0 Oct  1 12:34 /var/run/docker.sock

    The
    docker
    group should have
    rw
    (read-write) permissions.
    If the group is not
    docker
    or permissions are incorrect, fix it with:

    sudo chown root:docker /var/run/docker.sock
    sudo chmod 660 /var/run/docker.sock

After making changes, restart the Docker service:

sudo systemctl restart docker

4. Test Docker Without
sudo

Run the following command again without
sudo
:

docker run hello-world

You should now see the success message:

Hello from Docker!
This message shows that your installation appears to be working correctly.

5. Still Not Working?

If it still doesn't work, try the following additional steps:
A. Reboot the System

Sometimes group membership changes require a full system reboot to take effect. Reboot your machine:

sudo reboot

B. Check Docker Service Status

Ensure the Docker service is running:

sudo systemctl status docker

You should see something like:

● docker.service - Docker Application Container Engine
   Loaded: loaded (/lib/systemd/system/docker.service; enabled; vendor preset: enabled)
   Active: active (running) since ...

C. Verify Your Groups After Reboot

After rebooting, check your groups again:

groups $USER

Make sure
docker
is listed.
