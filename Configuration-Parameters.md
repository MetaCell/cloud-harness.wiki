Helm chart parameters.

Updating the table directly in markdown in this editor is not very convenient due to line breaks.
Tried to use Table formatter http://markdowntable.com/, to make it clearly arranged after one edits the table, but this is only helpful if the editor doesn't do line breaks.

Alternatives: 

* Use different markdown editor and just paste the modified table content here.
* We could try out: https://github.com/norwoodj/helm-docs
* Or maintain a CSV in the project directory, convert it to markdown once modified and paste content here.

| Name               | Description                                                                                                                                                | Default                                               |
|--------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------|
| backup.active      | Flag to enable/disable backups                                                                                                                             | false                                                 |
| backup.keep_days   | Number of days to keep backups                                                                                                                             | 7                                                     |
| backup.keep_weeks  | Number of weeks to keep backups                                                                                                                            | 4                                                     |
| backup.keep_months | Number of months to keep backups                                                                                                                           | 6                                                     |
| backup.suffix      | The file suffix added to backup files                                                                                                                      | .gz                                                   |
| backup.dir         | Target directory of backups                                                                                                                                | /backups - *the mount point of the persistent volume* |
| backup.resources   | Kubernetes resources definition, see [official docs](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) for allowed variables |                                                       |
|                    |                                                                                                                                                            |                                                       |
|                    |                                                                                                                                                            |                                                       |




CloudHarness Helm Chart

## Maintainers

| Name | Email | Url |
| ---- | ------ | --- |
| Filippo Ledda | filippo@metacell.us |  |
| Zoran Sinnema | zoran@metacell.us |  |

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| apps.dbapp.harness.database.auto | bool | `true` |  |
| apps.dbapp.harness.database.mongo.image | string | `"mongo:latest"` |  |
| apps.dbapp.harness.database.mongo.ports[0].name | string | `"http"` |  |
| apps.dbapp.harness.database.mongo.ports[0].port | int | `27017` |  |
| apps.dbapp.harness.database.name | string | `"dbapp-db"` |  |
| apps.dbapp.harness.database.neo4j.dbms_security_auth_enabled | string | `"false"` |  |
| apps.dbapp.harness.database.neo4j.image | string | `"neo4j:latest"` |  |
| apps.dbapp.harness.database.neo4j.memory.heap.initial | string | `"64M"` |  |
| apps.dbapp.harness.database.neo4j.memory.heap.max | string | `"128M"` |  |
| apps.dbapp.harness.database.neo4j.memory.pagecache.size | string | `"64M"` |  |
| apps.dbapp.harness.database.neo4j.memory.size | string | `"256M"` |  |
| apps.dbapp.harness.database.neo4j.ports[0].name | string | `"http"` |  |
| apps.dbapp.harness.database.neo4j.ports[0].port | int | `7474` |  |
| apps.dbapp.harness.database.neo4j.ports[1].name | string | `"bolt"` |  |
| apps.dbapp.harness.database.neo4j.ports[1].port | int | `7687` |  |
| apps.dbapp.harness.database.pass | string | `"metacell"` |  |
| apps.dbapp.harness.database.postgres.image | string | `"postgres:latest"` |  |
| apps.dbapp.harness.database.postgres.initialdb | string | `"cloudharness"` |  |
| apps.dbapp.harness.database.postgres.ports[0].name | string | `"http"` |  |
| apps.dbapp.harness.database.postgres.ports[0].port | int | `5432` |  |
| apps.dbapp.harness.database.resources.limits.cpu | string | `"1000m"` |  |
| apps.dbapp.harness.database.resources.limits.memory | string | `"2Gi"` |  |
| apps.dbapp.harness.database.resources.requests.cpu | string | `"100m"` |  |
| apps.dbapp.harness.database.resources.requests.memory | string | `"512Mi"` |  |
| apps.dbapp.harness.database.size | string | `"1Gi"` |  |
| apps.dbapp.harness.database.type | string | `"mongo"` |  |
| apps.dbapp.harness.database.user | string | `"mnp"` |  |
| apps.dbapp.harness.dependencies.build[0] | string | `"cloudharness-base"` |  |
| apps.dbapp.harness.dependencies.build[1] | string | `"cloudharness-frontend-build"` |  |
| apps.dbapp.harness.dependencies.build[2] | string | `"cloudharness-flask"` |  |
| apps.dbapp.harness.dependencies.hard | list | `[]` |  |
| apps.dbapp.harness.dependencies.soft | list | `[]` |  |
| apps.dbapp.harness.deployment.auto | bool | `true` |  |
| apps.dbapp.harness.deployment.image | string | `"dbapp:latest"` |  |
| apps.dbapp.harness.deployment.name | string | `"dbapp"` |  |
| apps.dbapp.harness.deployment.port | int | `8080` |  |
| apps.dbapp.harness.deployment.replicas | int | `1` |  |
| apps.dbapp.harness.deployment.resources.limits.cpu | string | `"500m"` |  |
| apps.dbapp.harness.deployment.resources.limits.memory | string | `"500Mi"` |  |
| apps.dbapp.harness.deployment.resources.requests.cpu | string | `"10m"` |  |
| apps.dbapp.harness.deployment.resources.requests.memory | string | `"32Mi"` |  |
| apps.dbapp.harness.domain | string | `nil` |  |
| apps.dbapp.harness.livenessProbe.path | string | `"/api/live"` |  |
| apps.dbapp.harness.livenessProbe.periodSeconds | int | `10` |  |
| apps.dbapp.harness.name | string | `"dbapp"` |  |
| apps.dbapp.harness.readinessProbe.path | string | `"/api/ready"` |  |
| apps.dbapp.harness.secured | bool | `false` |  |
| apps.dbapp.harness.service.auto | bool | `true` |  |
| apps.dbapp.harness.service.name | string | `"dbapp"` |  |
| apps.dbapp.harness.service.port | int | `8080` |  |
| apps.dbapp.harness.subdomain | string | `"dbapp"` |  |
| apps.dbapp.harness.uri_role_mapping[0].roles[0] | string | `"administrator"` |  |
| apps.dbapp.harness.uri_role_mapping[0].uri | string | `"/*"` |  |
| apps.dbapp.harness.use_services | list | `[]` |  |
| apps.dbapp.image | string | `"dbapp:latest"` |  |
| apps.dbapp.name | string | `"dbapp"` |  |
| apps.dbapp.port | int | `8080` |  |
| apps.dbapp.resources.limits.cpu | string | `"500m"` |  |
| apps.dbapp.resources.limits.memory | string | `"500Mi"` |  |
| apps.dbapp.resources.requests.cpu | string | `"10m"` |  |
| apps.dbapp.resources.requests.memory | string | `"32Mi"` |  |
| backup.active | bool | `false` |  |
| backup.dir | string | `"/backups"` |  |
| backup.keep_days | string | `"7"` |  |
| backup.keep_months | string | `"6"` |  |
| backup.keep_weeks | string | `"4"` |  |
| backup.resources.limits.cpu | string | `"50m"` |  |
| backup.resources.limits.memory | string | `"64Mi"` |  |
| backup.resources.requests.cpu | string | `"25m"` |  |
| backup.resources.requests.memory | string | `"32Mi"` |  |
| backup.schedule | string | `"@daily"` |  |
| backup.suffix | string | `".gz"` |  |
| domain | string | `"cloudharness.metacell.us"` |  |
| env[0].name | string | `"CH_VERSION"` |  |
| env[0].value | string | `"0.0.1"` |  |
| env[1].name | string | `"CH_CHART_VERSION"` |  |
| env[1].value | string | `"0.0.1"` |  |
| env[2].name | string | `"CH_DBAPP_NAME"` |  |
| env[2].value | string | `"dbapp"` |  |
| env[3].name | string | `"CH_DBAPP_SUBDOMAIN"` |  |
| env[3].value | string | `"dbapp"` |  |
| env[4].name | string | `"CH_DOMAIN"` |  |
| env[4].value | string | `"cloudharness.metacell.us"` |  |
| env[5].name | string | `"CH_IMAGE_REGISTRY"` |  |
| env[5].value | string | `""` |  |
| env[6].name | string | `"CH_IMAGE_TAG"` |  |
| env[6].value | string | `"latest"` |  |
| fullnameOverride | string | `""` |  |
| ingress.enabled | bool | `true` |  |
| ingress.letsencrypt.email | string | `"filippo@metacell.us"` |  |
| ingress.name | string | `"cloudharness-ingress"` |  |
| ingress.ssl_redirect | bool | `true` |  |
| local | bool | `true` |  |
| localIp | string | `"192.168.64.3"` |  |
| mainapp | string | `"accounts"` |  |
| nameOverride | string | `""` |  |
| namespace | string | `"ch"` |  |
| privenv[0].name | string | `"CH_SECRET"` |  |
| privenv[0].value | string | `"In God we trust; all others must bring data. ― W. Edwards Deming"` |  |
| registry.name | string | `""` |  |
| registry.secret | string | `""` |  |
| secured_gatekeepers | bool | `true` |  |
| tag | string | `"latest"` |  |
| tls | string | `"cloudharness-metacell-us-tls"` |  |
