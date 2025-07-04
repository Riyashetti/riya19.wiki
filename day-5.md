_        **Day 5**_

_Go to docker hub & login_

_docker pull hello-world_

_docker images _

_docker run hello-world_

_search "busy box" in Docker Hub_

_docker pull busybox:1.32.0_

_docker images _

_docker run busybox:latest _

_**Day 4 After creating Swarm:**_

_docker network create --driver overlay vote _

_docker network ls_

_docker node ls_

_docker service create --network vote --name voteapp --replicas 6 -p 8080:80 docker/example-voting-app-vote_


_docker service ls _

_docker service ps voteapp _



_docker run --name supergrok -d jpetazzo/supergrok _


_docker logs supergrok_



_docker service create --name redis --network vote redis _

_docker service ls_


