Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ 
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ docker -v
Docker version 29.9.2-2, build a82e528901260c8df6073311379eac65f92db204
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ docker info
Client:
 Version:    29.9.2-2
 Context:    default
 Debug Mode: false
 Plugins:
  buildx: Docker Buildx (Docker Inc.)
    Version:  v0.38.1
    Path:     /usr/libexec/docker/cli-plugins/docker-buildx
  compose: Docker Compose (Docker Inc.)
    Version:  v5.6.1
    Path:     /usr/libexec/docker/cli-plugins/docker-compose

Server:
 Containers: 1
  Running: 0
  Paused: 0
  Stopped: 1
 Images: 2
 Server Version: 29.9.2-2
 Storage Driver: overlayfs
  driver-type: io.containerd.snapshotter.v1
 Logging Driver: json-file
 Cgroup Driver: cgroupfs
 Cgroup Version: 2
 Plugins:
  Volume: local
  Network: bridge host ipvlan macvlan null overlay
  Log: awslogs fluentd gcplogs gelf journald json-file local splunk syslog
 CDI spec directories:
  /etc/cdi
  /var/run/cdi
 Swarm: inactive
 Runtimes: runc io.containerd.runc.v2
 Default Runtime: runc
 Init Binary: docker-init
 containerd version: b7a25261e029d68978bbf290df0a62fc819b3c51
 runc version: 29dd3dc2b13b4123162e5fe132504bb4b15569f1
 init version: 
 Security Options:
  apparmor
   Profile: default
  seccomp
   Profile: builtin
  cgroupns
 Kernel Version: 6.8.0-1070-azure
 Operating System: Ubuntu 24.04.5 LTS (containerized)
 OSType: linux
 Architecture: x86_64
 CPUs: 2
 Total Memory: 7.756GiB
 Name: codespaces-d7f2d3
 ID: 2e0e4f4b-98cb-46a8-889d-25fd511a1f67
 Docker Root Dir: /var/lib/docker
 Debug Mode: false
 Username: codespacesdev
 Experimental: false
 Insecure Registries:
  127.0.0.0/8
  ::1/128
 Live Restore Enabled: false
 Firewall Backend: iptables
  EnableUserlandProxy: true
  UserlandProxyPath: /usr/libexec/docker/docker-proxy

@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ docker help
Usage:  docker [OPTIONS] COMMAND

A self-sufficient runtime for containers

Common Commands:
  run         Create and run a new container from an image
  exec        Execute a command in a running container
  ps          List containers
  build       Build an image from a Dockerfile
  bake        Build from a file
  pull        Download an image from a registry
  push        Upload an image to a registry
  images      List images
  login       Authenticate to a registry
  logout      Log out from a registry
  search      Search Docker Hub for images
  version     Show the Docker version information
  info        Display system-wide information

Management Commands:
  builder     Manage builds
  buildx*     Docker Buildx
  compose*    Docker Compose
  container   Manage containers
  context     Manage contexts
  image       Manage images
  manifest    Manage Docker image manifests and manifest lists
  network     Manage networks
  plugin      Manage plugins
  system      Manage Docker
  volume      Manage volumes

Swarm Commands:
  swarm       Manage Swarm

Commands:
  attach      Attach local standard input, output, and error streams to a running container
  commit      Create a new image from a container's changes
  cp          Copy files/folders between a container and the local filesystem
  create      Create a new container
  diff        Inspect changes to files or directories on a container's filesystem
  events      Get real time events from the server
  export      Export a container's filesystem as a tar archive
  history     Show the history of an image
  import      Import the contents from a tarball to create a filesystem image
  inspect     Return low-level information on Docker objects
  kill        Kill one or more running containers
  load        Load an image from a tar archive or STDIN
  logs        Fetch the logs of a container
  pause       Pause all processes within one or more containers
  port        List port mappings or a specific mapping for the container
  rename      Rename a container
  restart     Restart one or more containers
  rm          Remove one or more containers
  rmi         Remove one or more images
  save        Save one or more images to a tar archive (streamed to STDOUT by default)
  start       Start one or more stopped containers
  stats       Display a live stream of container(s) resource usage statistics
  stop        Stop one or more running containers
  tag         Create a tag TARGET_IMAGE that refers to SOURCE_IMAGE
  top         Display the running processes of a container
  unpause     Unpause all processes within one or more containers
  update      Update configuration of one or more containers
  wait        Block until one or more containers stop, then print their exit codes

Global Options:
      --config string      Location of client config files (default "/home/codespace/.docker")
  -c, --context string     Name of the context to use to connect to the daemon (overrides DOCKER_HOST env var and default context set with "docker context use")
  -D, --debug              Enable debug mode
  -H, --host string        Daemon socket to connect to
  -l, --log-level string   Set the logging level ("debug", "info", "warn", "error", "fatal") (default "info")
      --tls                Use TLS; implied by --tlsverify
      --tlscacert string   Trust certs signed only by this CA (default "/home/codespace/.docker/ca.pem")
      --tlscert string     Path to TLS certificate file (default "/home/codespace/.docker/cert.pem")
      --tlskey string      Path to TLS key file (default "/home/codespace/.docker/key.pem")
      --tlsverify          Use TLS and verify the remote
  -v, --version            Print version information and quit

Run 'docker COMMAND --help' for more information on a command.

For more help on how to use Docker, head to https://docs.docker.com/go/guides/
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ docker ps
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ docker ps -a
CONTAINER ID   IMAGE     COMMAND                  CREATED          STATUS                      PORTS     NAMES
874969afb341   nginx     "/docker-entrypoint.…"   34 minutes ago   Exited (0) 31 minutes ago             distracted_pasteur
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ docker images
                                                                                                                                                     i Info →   U  In Use
IMAGE                          ID             DISK USAGE   CONTENT SIZE   EXTRA
nginx:latest                   de707b1306d4        255MB         69.8MB    U   
nginx:stable-alpine3.24-slim   2192246648c6       29.6MB         8.74MB        
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ docker run nginx:stable-alpine3.24-slim
/docker-entrypoint.sh: /docker-entrypoint.d/ is not empty, will attempt to perform configuration
/docker-entrypoint.sh: Looking for shell scripts in /docker-entrypoint.d/
/docker-entrypoint.sh: Launching /docker-entrypoint.d/10-listen-on-ipv6-by-default.sh
10-listen-on-ipv6-by-default.sh: info: Getting the checksum of /etc/nginx/conf.d/default.conf
10-listen-on-ipv6-by-default.sh: info: Enabled listen on IPv6 in /etc/nginx/conf.d/default.conf
/docker-entrypoint.sh: Sourcing /docker-entrypoint.d/15-local-resolvers.envsh
/docker-entrypoint.sh: Launching /docker-entrypoint.d/20-envsubst-on-templates.sh
/docker-entrypoint.sh: Launching /docker-entrypoint.d/30-tune-worker-processes.sh
/docker-entrypoint.sh: Configuration complete; ready for start up
2026/12/13 07:49:35 [notice] 1#1: using the "epoll" event method
2026/12/13 07:49:35 [notice] 1#1: nginx/1.30.9
2026/12/13 07:49:35 [notice] 1#1: built by gcc 15.2.0 (Alpine 15.2.0) 
2026/12/13 07:49:35 [notice] 1#1: OS: Linux 6.8.0-1070-azure
2026/12/13 07:49:35 [notice] 1#1: getrlimit(RLIMIT_NOFILE): 1024:524288
2026/12/13 07:49:35 [notice] 1#1: start worker processes
2026/12/13 07:49:35 [notice] 1#1: start worker process 30
2026/12/13 07:49:35 [notice] 1#1: start worker process 31
^C2026/12/13 07:50:09 [notice] 1#1: signal 2 (SIGINT) received, exiting
2026/12/13 07:50:09 [notice] 30#30: exiting
2026/12/13 07:50:09 [notice] 30#30: exit
2026/12/13 07:50:09 [notice] 31#31: exiting
2026/12/13 07:50:09 [notice] 31#31: exit
2026/12/13 07:50:09 [notice] 1#1: signal 17 (SIGCHLD) received from 31
2026/12/13 07:50:09 [notice] 1#1: worker process 30 exited with code 0
2026/12/13 07:50:09 [notice] 1#1: worker process 31 exited with code 0
2026/12/13 07:50:09 [notice] 1#1: exit
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ docker run -d nginx:stable-alpine3.24-slim
c8e49f417ed27ecc370426d48d63db1fcd63b05b1ec908a00b2235e772657229
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ docker ps
CONTAINER ID   IMAGE                          COMMAND                  CREATED          STATUS          PORTS     NAMES
c8e49f417ed2   nginx:stable-alpine3.24-slim   "/docker-entrypoint.…"   14 seconds ago   Up 13 seconds   80/tcp    modest_wilson
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ docker ps -a
CONTAINER ID   IMAGE                          COMMAND                  CREATED              STATUS                      PORTS     NAMES
c8e49f417ed2   nginx:stable-alpine3.24-slim   "/docker-entrypoint.…"   36 seconds ago       Up 36 seconds               80/tcp    modest_wilson
88b4e74aaa44   nginx:stable-alpine3.24-slim   "/docker-entrypoint.…"   About a minute ago   Exited (0) 46 seconds ago             wonderful_kilby
874969afb341   nginx                          "/docker-entrypoint.…"   36 minutes ago       Exited (0) 33 minutes ago             distracted_pasteur
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ docker stop c8e49f417ed2
c8e49f417ed2
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ docker ps
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ docker ps -a
CONTAINER ID   IMAGE                          COMMAND                  CREATED              STATUS                          PORTS     NAMES
c8e49f417ed2   nginx:stable-alpine3.24-slim   "/docker-entrypoint.…"   About a minute ago   Exited (0) 13 seconds ago                 modest_wilson
88b4e74aaa44   nginx:stable-alpine3.24-slim   "/docker-entrypoint.…"   2 minutes ago        Exited (0) About a minute ago             wonderful_kilby
874969afb341   nginx                          "/docker-entrypoint.…"   37 minutes ago       Exited (0) 34 minutes ago                 distracted_pasteur
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ docker start c8e49f417ed2
c8e49f417ed2
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ docker ps -a
CONTAINER ID   IMAGE                          COMMAND                  CREATED          STATUS                      PORTS     NAMES
c8e49f417ed2   nginx:stable-alpine3.24-slim   "/docker-entrypoint.…"   2 minutes ago    Up 4 seconds                80/tcp    modest_wilson
88b4e74aaa44   nginx:stable-alpine3.24-slim   "/docker-entrypoint.…"   2 minutes ago    Exited (0) 2 minutes ago              wonderful_kilby
874969afb341   nginx                          "/docker-entrypoint.…"   37 minutes ago   Exited (0) 35 minutes ago             distracted_pasteur
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ docker exec -it web1 bash
Error response from daemon: No such container: web1
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ touch dockerfile
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ docker build -t Myapp
ERROR: docker: 'docker buildx build' requires 1 argument

Usage:  docker buildx build [OPTIONS] PATH | URL | -

Run 'docker buildx build --help' for more information
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ docker build -t Myapp .
[+] Building 0.0s (0/0)                                                                                                                                   docker:default
ERROR: failed to build: invalid tag "Myapp": repository name must be lowercase
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ docker build -t myapp .
[+] Building 0.1s (1/1) FINISHED                                                                                                                          docker:default
 => [internal] load build definition from dockerfile                                                                                                                0.0s
 => => transferring dockerfile: 31B                                                                                                                                 0.0s
ERROR: failed to build: failed to solve: the Dockerfile cannot be empty
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ docker images
                                                                                                                                                     i Info →   U  In Use
IMAGE                          ID             DISK USAGE   CONTENT SIZE   EXTRA
nginx:latest                   de707b1306d4        255MB         69.8MB    U   
nginx:stable-alpine3.24-slim   2192246648c6       29.6MB         8.74MB    U   
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ docker volume ls
DRIVER    VOLUME NAME
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ docker ps -q
c8e49f417ed2
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ docker run
docker: 'docker run' requires at least 1 argument

Usage:  docker run [OPTIONS] IMAGE [COMMAND] [ARG...]

See 'docker run --help' for more information
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ docker images
                                                                                                                                                     i Info →   U  In Use
IMAGE                          ID             DISK USAGE   CONTENT SIZE   EXTRA
nginx:latest                   de707b1306d4        255MB         69.8MB    U   
nginx:stable-alpine3.24-slim   2192246648c6       29.6MB         8.74MB    U   
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ docker run -d --name web1 -p 8081:80 nginx:stable-alpine3.24-slim
b6384f0e948fdca376079ed9026193da96548b3e75c91da09ad02fc1dfe9d63e
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ docker ps
CONTAINER ID   IMAGE                          COMMAND                  CREATED         STATUS         PORTS                                     NAMES
b6384f0e948f   nginx:stable-alpine3.24-slim   "/docker-entrypoint.…"   7 seconds ago   Up 7 seconds   0.0.0.0:8081->80/tcp, [::]:8081->80/tcp   web1
c8e49f417ed2   nginx:stable-alpine3.24-slim   "/docker-entrypoint.…"   8 minutes ago   Up 6 minutes   80/tcp                                    modest_wilson
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ docker run -d --name web2 -p 8082:80 nginx:stable-alpine3.24-slimdocker run -d --name web2 -p 8082:80 nginx:stable-alpine3.24-slim
Unable to find image 'nginx:stable-alpine3.24-slimdocker' locally
docker: Error response from daemon: failed to resolve reference "docker.io/library/nginx:stable-alpine3.24-slimdocker": docker.io/library/nginx:stable-alpine3.24-slimdocker: not found

Run 'docker run --help' for more information
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ docker ps
CONTAINER ID   IMAGE                          COMMAND                  CREATED          STATUS          PORTS                                     NAMES
b6384f0e948f   nginx:stable-alpine3.24-slim   "/docker-entrypoint.…"   53 seconds ago   Up 53 seconds   0.0.0.0:8081->80/tcp, [::]:8081->80/tcp   web1
c8e49f417ed2   nginx:stable-alpine3.24-slim   "/docker-entrypoint.…"   9 minutes ago    Up 7 minutes    80/tcp                                    modest_wilson
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ docker run -d --name web2 -p 8082:80 nginx:stable-alpine3.24-slim
074a0d328a29cffce87b0c8f495cb61951de00183a090cae0e872377df1adb7b
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ docker ps
CONTAINER ID   IMAGE                          COMMAND                  CREATED              STATUS              PORTS                                     NAMES
074a0d328a29   nginx:stable-alpine3.24-slim   "/docker-entrypoint.…"   4 seconds ago        Up 3 seconds        0.0.0.0:8082->80/tcp, [::]:8082->80/tcp   web2
b6384f0e948f   nginx:stable-alpine3.24-slim   "/docker-entrypoint.…"   About a minute ago   Up About a minute   0.0.0.0:8081->80/tcp, [::]:8081->80/tcp   web1
c8e49f417ed2   nginx:stable-alpine3.24-slim   "/docker-entrypoint.…"   9 minutes ago        Up 7 minutes        80/tcp                                    modest_wilson
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ docker run -d --name web3 -p 8083:80 nginx:stable-alpine3.24-slim
1c61dcefc51225b54b278eaeb4ea5cc8d8cd181839b4a4f4af60e4279f5a84a3
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ docker ps
CONTAINER ID   IMAGE                          COMMAND                  CREATED              STATUS              PORTS                                     NAMES
1c61dcefc512   nginx:stable-alpine3.24-slim   "/docker-entrypoint.…"   10 seconds ago       Up 9 seconds        0.0.0.0:8083->80/tcp, [::]:8083->80/tcp   web3
074a0d328a29   nginx:stable-alpine3.24-slim   "/docker-entrypoint.…"   About a minute ago   Up About a minute   0.0.0.0:8082->80/tcp, [::]:8082->80/tcp   web2
b6384f0e948f   nginx:stable-alpine3.24-slim   "/docker-entrypoint.…"   2 minutes ago        Up 2 minutes        0.0.0.0:8081->80/tcp, [::]:8081->80/tcp   web1
c8e49f417ed2   nginx:stable-alpine3.24-slim   "/docker-entrypoint.…"   10 minutes ago       Up 8 minutes        80/tcp                                    modest_wilson
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ pwd
/workspaces/Aman13
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ ls
README.md  dockerfile
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ touch DOCKER-PRACTICE.md
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ ls
DOCKER-PRACTICE.md  README.md  dockerfile
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ nano DOCKER-PRACTICE.md
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ nano DOCKER-PRACTICE.md
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ git status
On branch main
Your branch is up to date with 'origin/main'.

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        DOCKER-PRACTICE.md
        dockerfile

nothing added to commit but untracked files present (use "git add" to track)
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ git add .
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ git commit -m "Added Docker learning and practice commands"
[main c6a559b] Added Docker learning and practice commands
 2 files changed, 31 insertions(+)
 create mode 100644 DOCKER-PRACTICE.md
 create mode 100644 dockerfile
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ git push origin main
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 2 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (4/4), 591 bytes | 591.00 KiB/s, done.
Total 4 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/Amansingh-cpu263/Aman13
   639ae59..c6a559b  main -> main
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ ls
DOCKER-PRACTICE.md  README.md  dockerfile
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ pwd
/workspaces/Aman13
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ gitstatus
bash: gitstatus: command not found
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $ git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
@Amansingh-cpu263 ➜ /workspaces/Aman13 (main) $
