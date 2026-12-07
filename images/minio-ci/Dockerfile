# MinIO for the service containers of nx-e2e.yml. GitHub service containers take no command,
# and the MinIO image prints its help without one: this image only adds the default command.
# Base: the copy of the last MinIO image used by the homelab (private on GHCR).
FROM ghcr.io/simoncamilotti/minio:RELEASE.2025-09-07T16-13-09Z@sha256:a1a8bd4ac40ad7881a245bab97323e18f971e4d4cba2c2007ec1bedd21cbaba2
CMD ["server", "/data"]
