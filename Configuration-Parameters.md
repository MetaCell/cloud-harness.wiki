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
