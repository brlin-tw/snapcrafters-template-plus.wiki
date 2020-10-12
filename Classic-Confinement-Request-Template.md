## Maintenance
* [ ] [The `store-requests` category in the Snapcraft Forum](https://forum.snapcraft.io/c/store-requests)

## Classic confinement request for the _snap_name_ snap
Dear @reviewers, @advocacy team, and snappy @architects,

I would like to request classic confinement for my snap _snap_name_ (<https://snapcraft.io/_snap_name_>) according to the [process for reviewing classic confinement snaps](https://forum.snapcraft.io/t/process-for-reviewing-classic-confinement-snaps/1460).

Recipe source: <https://github.com/Lin-Buo-Ren/pre-commit-snap>

## Reasonings
### Requires arbitrary command access
Some pre-commit hook, like <https://github.com/jumanjihouse/pre-commit-hooks#shellcheck> requires arbitrary third-party commands which are not possible to embed them into the snap

<hr>

As a result, the snap is not likely to be strictly confined and requires classic confinement.  
Thanks in advance!