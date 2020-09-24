This is a short guide on how to update ovishpc images on dockerhub.
- [Web Login](#web-login)
- [Access Token and CLI Login](#access-token-and-cli-login)
- [Pull an Image](#Pull-an-Image)
- [Create and Run a Container](#Create-and-Run-a-Container)
- [Modify the Container](#Modify-the-Container)
- [Commit the Change](#Commit-the-Change)
- [Push to dockerhub](#Push-to-dockerhub)
- [Remove the Container](#Remove-the-Container)

Web Login
---------
Go to https://hub.docker.com and login with username `ovishpc`. Ask Narate for the password, or simply "forgot password" and check `ovis-help@sandia.gov` e-mail.

Access Token and CLI Login
--------------------------
- After logged in on the web, go to https://hub.docker.com/settings/security and click "New Access Token".
- Then, name an access token for others to know the purpose of the access token. It may just be your name so that our team knows who created and used the token.
- Click "Create", and don't close the dialog that has the token yet.
- On CLI,
```sh
$ docker login --username ovishpc
```
- Then, paste the token when you're asked for it.

Pull an Image
-------------
```sh
root@baremetal$ docker pull ovishpc/ldmscon2020-single
# Change ldmscon2020-single to any image you want
```

Create and Run a Container
--------------------------
```sh
docker run -it --hostname mycont --name mycont ovishpc/ldmscon2020-single bash
```
Note: 
- `-i` option means interactive, `-t` option means tty, so that `bash` in the container connects to your tty.
- `--hostname mycont` so that you see `mycont` is the container's hostname. If this is not set, a randomly generated hostname will be used an may be confusing when seeing it on the bash prompt.
- `--name mycont` to name the container `mycont` to make it easy to refer to on the docker host. If this is not given, also another randomly generated name (which is also different from the hostname) will be used and could be confusing.

Modify the Container
--------------------
You may modify the content in the container from `bash` within the container, or if you need to copy files from docker host (your bare metal machine) you can use:
```sh
root@baremetal$ docker cp FILE_OR_DIR_PATH mycont:DEST_DIR
# Please note that docker cp is recursive, and it will create a new directory in DEST_DIR.
# For example,
#     docker cp /home/user mycont:/home/user
# will create /home/user/user directory wile
#     docker cp /home/user mycont:/home
# is what we really want
```

Commit the Change
-----------------
After container modification is done, you can commit its contents to the image on the host CLI as follows:
```sh
root@baremetal$ docker commit mycont ovishpc/ldmscon2020-single
```

Push to dockerhub
-----------------
```sh
root@baremetal$ docker push ovishpc/ldmscon2020-single
```

Remove the Container
--------------------
When `bash` exited, your container will be in stop state, but has not yet been removed. To remove the container:
```sh
root@baremetal$ docker rm mycont
```