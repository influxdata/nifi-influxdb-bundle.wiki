## Releases

The releases are hosted on [GitHub Releases page](https://github.com/bonitoo-io/nifi-influxdb-bundle/releases).

### Deployment

- **snapshot** - performed automatically by TravisCI
- **stable** - performed via `/scripts/release.sh` script. Parameters:
  
   - `-r` - specify release version
   - `-d` - specify next development version
 
```bash
#
# Release a stable version 1.2 and set a next development version to 1.3
#
> ./scripts/release.sh -r 1.2 -d 1.3-SNAPSHOT
```