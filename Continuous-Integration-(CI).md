- Gogs + Drone + Docker
    - [Gogs](https://gogs.io/): a painless self-hosted Git service.
        - [Dockerized Gogs git server and alpine postgres in 20 minutes or less](https://garthwaite.org/docker-gogs.html)
        - [Run your own GitHub-like service with the help of Docker](http://blog.hypriot.com/post/run-your-own-github-like-service-with-docker/)
    - [Drone](https://github.com/drone/drone): Continuous Delivery platform built on Docker, written in Go ([docs](http://docs.drone.io/), [readme](http://readme.drone.io/))
    - [Running Gogs and Drone with docker-compose](https://discuss.drone.io/t/running-gogs-and-drone-with-docker-compose/173)
    - [GitHub:drone-demos/drone-with-go
](https://github.com/drone-demos/drone-with-go)


- [Jenkins](https://jenkins.io/): self-contained Java-based automation server; provides hundreds of plugins to support building, deploying and automating any project; with packages for Windows, Mac OS X and other Unix-like operating systems.
    - [Gitlab](https://github.com/gitlabhq/gitlabhq) & [Gitlab CI](https://about.gitlab.com/gitlab-ci/) & [GitLab-Jenkins integration](http://doc.gitlab.com/ee/integration/jenkins.html)
    - [extensions.gnome-org: jenkins indicator](https://extensions.gnome.org/extension/399/jenkins-ci-server-indicator/)

# [Docker](https://www.docker.com/)

- [Docker Overview](https://docs.docker.com/engine/understanding-docker/)
- Win and macOs: [Docker Toolbox](https://www.docker.com/toolbox), which requires [VirtualBox](https://www.virtualbox.org/).
    - On Win10 with Hyper-V enabled, [Docker for Windows](https://store.docker.com/editions/community/docker-ce-desktop-windows) is preferred.
    - [Issue when using -it on Windows](https://github.com/docker/docker/issues/12469), solution: prepend `winpty`.
- [Dockerfile reference](https://docs.docker.com/engine/reference/builder/)
    - [Best practices for writing Dockerfiles](https://docs.docker.com/engine/userguide/eng-image/dockerfile_best-practices/)

## Propietary applications inside a docker container

- [Sandboxing proprietary applications with Docker](http://www.jann.cc/2014/09/06/sandboxing_proprietary_applications_with_docker.html)
    - [Installing Xilinx ISE](http://www.jann.cc/2014/09/08/installing_xilinx_ise_inside_a_docker_container.html)

### Precision inside `fedora:latest`

#### Install

```
docker run --name mgps -it \
           -v $(pwd):/work:z \
           -v /tmp/.X11-unix/:/tmp/.X11-unix \
           -e DISPLAY=unix$DISPLAY \
           fedora:latest bash -c "dnf update -y && dnf install -y java*openjdk && /work/Precision-linux64-2015.2.bin"
```

Follow the steps in the installation GUI and select `/opt/` as the target path. When finished:

```
docker cp mgps:/opt/ tmpdir/tmpopt
docker rm mgps
```

Reorder content as desired, and add the following Dockerfile to `tmpdir`:

```
FROM fedora:latest

WORKDIR /work

COPY /tmpopt/ /opt/

RUN dnf install -y redhat-lsb libX11 libXft \
  && printf '#!/bin/bash\neval "/opt/PS2015.2.10/bin/${1} ${@:2}"\n' > /usr/bin/pspath \
  && chmod +x /usr/bin/pspath \
  && echo '/opt/PS2015.2.10/bin/lmgrd -c /opt/<mg.lic> -l /opt/log.log && sleep 3s && cat /opt/log.log' > /etc/profile.d/init_lmgrd.sh'

ENV LM_LICENSE_FILE="<port@myhost>"
```

where `<mg.lic>` is the license file you obtained from the vendor, and `<port@myhost>` must match the settings in that file.

Last, from `tmpdir`, run:

```
docker build -t <myimage> .
```

#### Run

```
docker run --rm -it \
           -v /tmp/.X11-unix/:/tmp/.X11-unix \
           -e DISPLAY=unix$DISPLAY \
           -h "<myhost>" \
           --mac-address="<mymac>"
           <myimage>
```

where `<myhost>`, `<mymac>` and `<myimage>` must match the values used when installing.


### ModelSim/QuestaSim inside `fedora:latest`

The same steps as for Precision should be followed. However, ModelSim/QuestaSim [might not behave as expected](http://slavisa-jovanovic.com/linux/2015/05/20/how-to-install-modelsim-under-fedora-21.html) with versions of `freetype` newer than `2.4.12`. Therefore, it is recommended to install that version, by prepending the following line to the install call:

```
 dnf install -y make gcc wget && wget --content-disposition https://sourceforge.net/projects/freetype/files/freetype2/2.4.12/freetype-2.4.12.tar.gz/download -O - | tar -xz && cd freetype-2.4.12 && ./configure --prefix=/opt/MentorGraphics/freetype --exec-prefix=/opt/MentorGraphics/freetype && make && make install && export LD_LIBRARY_PATH=/opt/MentorGraphics/freetype/lib/ &&
```

## UI for management and visualization

- [portainer](http://portainer.io/): the easiest way to manage Docker; is an open-source lightweight management UI which allows you to easily manage your Docker host or Swarm cluster.
- [dockviz](https://github.com/justone/dockviz): takes Docker image and container information and presents in different ways, to help you understand what's going on inside the system

## Lightweight hosts to run docker containers

- [boot2docker.io](http://boot2docker.io/): a lightweight Linux distribution based on [Tiny Core Linux](http://tinycorelinux.net/) made specifically to run Docker containers.
- [RancherOS](http://rancher.com/rancher-os/)
- blog.docker.com
    - [2015/02/the-new-minimalist-operating-systems](https://blog.docker.com/2015/02/the-new-minimalist-operating-systems)
    - [2015/03/tiny-docker-operating-systems](https://blog.docker.com/2015/03/tiny-docker-operating-systems/)

## Orchestration

- [shipyard](https://github.com/shipyard/shipyard): multi-host, cluster management, that uses [Docker Swarm](https://docs.docker.com/engine/swarm/) for cluster resourcing and scheduling.
    - [Orchestrating a cluster of Docker servers with Shipyard](http://www.ovh.com/us/es/g1762.orchestrating_a_cluster_of_docker_servers_with_shipyard)
- [Kubernetes](https://github.com/kubernetes/kubernetes): Production-Grade Container Orchestration; automated container deployment, scaling, and management.