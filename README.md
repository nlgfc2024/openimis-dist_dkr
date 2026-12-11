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

Include both volumes in the server's backups, for example:

```bash
docker run --rm -v ${PROJECT_NAME:-openimis}_file_storage:/data -v "$PWD":/backup alpine \
  tar czf /backup/file_storage.tar.gz -C /data .
```

The volume name is `<compose project>_file_storage`; `docker volume ls` shows it.

### Moving existing files into the volume

A server that ran without the `file_storage` volume kept these files inside each container. Copy them out before the containers are recreated, then into the volume:

```bash
# Before the upgrade, while the old containers are still running
mkdir -p file_storage
docker compose cp backend:/openimis-be/openIMIS/file_storage/. file_storage/
docker compose cp scheduler:/openimis-be/openIMIS/file_storage/. file_storage/
for i in $(seq 1 ${WORKER_REPLICAS:-3}); do
  docker compose cp --index $i worker:/openimis-be/openIMIS/file_storage/. file_storage/
done

# After the upgrade
docker compose cp file_storage/. backend:/openimis-be/openIMIS/file_storage/
```
