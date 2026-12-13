<center>
<img src="https://openimis.org/themes/custom/ffw/logo.svg" width="200px" alt="openIMIS logo" />
</center>

# openIMIS Distribution

This repository provides configuration files for deploying openIMIS via Docker. This is intended to help you setup all components to quickly setup, test and evaluate the solution.

Detailed instructions are in our Wiki: [Installation Guide](https://openimis.atlassian.net/wiki/spaces/OP/pages/963182705/MO1.1+Install+the+modular+openIMIS+using+Docker)


## Uploaded files

The backend, worker and scheduler containers share two named volumes, so files survive when containers are recreated (for example, on an upgrade):

- `photos`: insuree photos (`/openimis-be/openIMIS/images/insurees`);
- `file_storage`: Django's `MEDIA_ROOT` (`/openimis-be/openIMIS/file_storage`), for uploaded documents such as Kobo applicant documents and business plans.

Include both volumes in the server's backups. Reading them through the running backend container avoids guessing the volume names, which Compose derives from the compose project:

```bash
docker run --rm --volumes-from "$(docker compose ps -q backend)" -v "$PWD":/backup alpine \
  tar czf /backup/file_storage.tar.gz -C /openimis-be/openIMIS/file_storage .
docker run --rm --volumes-from "$(docker compose ps -q backend)" -v "$PWD":/backup alpine \
  tar czf /backup/photos.tar.gz -C /openimis-be/openIMIS/images/insurees .
```

### Moving existing files into the volume

A server that ran without the `file_storage` volume kept these files inside each container. Before the upgrade, while the old containers are still running, copy each container's files into its own folder:

```bash
mkdir -p file_storage-copy/backend file_storage-copy/scheduler
docker compose cp backend:/openimis-be/openIMIS/file_storage/. file_storage-copy/backend/
docker compose cp scheduler:/openimis-be/openIMIS/file_storage/. file_storage-copy/scheduler/
for i in $(seq 1 ${WORKER_REPLICAS:-3}); do
  mkdir -p file_storage-copy/worker-$i
  docker compose cp --index $i worker:/openimis-be/openIMIS/file_storage/. file_storage-copy/worker-$i/
done
```

List the paths found in more than one container with different content, and decide which copy to keep before going on (remove the others from their folders):

```bash
cd file_storage-copy
find . -mindepth 2 -type f -printf '%P\n' | cut -d/ -f2- | sort | uniq -d | while read -r f; do
  [ "$(md5sum */"$f" 2>/dev/null | cut -d' ' -f1 | sort -u | wc -l)" -gt 1 ] && echo "differs: $f"
done
cd ..
```

After the upgrade, copy every folder into the volume:

```bash
for folder in file_storage-copy/*/; do
  docker compose cp "$folder." backend:/openimis-be/openIMIS/file_storage/
done
```
