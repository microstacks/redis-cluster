<!-- Copyright 2026 Infranet Technologies, PBC; Author: Ashish Thakwani
SPDX-License-Identifier: BUSL-1.1
Change Date: Four years after first public distribution of this version under BUSL-1.1.
Change License: MPL-2.0 (see LICENSE). -->

# Redis Cluster

Six Redis vectors form a cluster with three primaries and one replica per primary.

This repository is a [Microstacks Block Stack](https://github.com/microstacks/stack).
Use a [Shell](https://github.com/microstacks/shell) build with GitHub deployment
support; the published alpha.1 binary does not include it.

## Deploy

```sh
stack deploy --stage github.com/microstacks/redis-cluster-example redis-cluster.microstacks.local
for replica in 2 3 4 5 6; do
  stack scale redis-cluster.microstacks.local/redis
done
stack snap -r redis-cluster.microstacks.local
stack ps -r redis-cluster.microstacks.local
```

Visit [redis-cluster.microstacks.local](http://redis-cluster.microstacks.local/). The configuration job joins the cluster after all six endpoints respond. Open Redis Insight after the job completes.

## Clean Up

```sh
stack kill -r redis-cluster.microstacks.local
```
