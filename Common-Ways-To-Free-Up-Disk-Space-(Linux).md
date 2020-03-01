## journalctl
Check how much disk space is currently used by [journalctl](https://ma.ttias.be/clear-systemd-journal/) with `journalctl --disk-usage`.
Reduce the amount of saved logs for journalctl to 5 days worth of logs.

`journalctl --vacuum-time=5d`

## Docker
See [How To Remove Docker Images, Containers, and Volumes](https://www.digitalocean.com/community/tutorials/how-to-remove-docker-images-containers-and-volumes) for more in depth info.
**Note that this may/will delete data in databases run in Docker on your computer in Docker volumes.**

### Remove Dangling Resources
`docker system prune`

### Remove Stopped Containers and Unused Images
`docker system prune -a`

### Remove Dangling Images
`docker images purge`

### Remove Dangling Volumes
`docker volume prune`

## Pacman (Arch Linux)
Delete all cached packages found in `/var/cache/pacman/pkg`.

`sudo pacman -Sc`