Helm chart parameters.

| Name        	    | Description                     	| Default 	|
|-------------      |---------------------------------	|---------	|
| backup.active     | Flag to enable/disable backups   | false      |
| backup.keep_days  |   Number of days to keep backups  | 7        	|
| backup.keep_weeks |  Number of weeks to keep backups |  4       	|
| backup.keep_months  |  Number of months to keep backups    |6         	|
| backup.suffix      	| The file suffix added to backup files  | .gz   	|
| backup.dir         	| Target directory of backups     	|  /backups - *the mount point of the persistent volume*|
| backup.resources   	| Kubernetes resources definition, see [official docs](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) for allowed variables 	|         	|
|             	|                                 	|         	|
|             	|                                 	|         	|