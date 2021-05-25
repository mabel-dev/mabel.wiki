## Environment Settings

| Setting | Affect | Default Value |
| ------- | ------ | ----- |
| COLORTERM | Adds color to logs to assist with reading them | False = Off |
| DUAL_LOG | Logs to StackDriver and to standard out | False = Off |
| IGNORE_STACKDRIVER | Ignores the installation of the `google.cloud.logging` libraries | False = Off |
| RESOURCE_MONITORING | Reports memory consumption every second via logs | False = Off |
| LOGGING_LEVEL | Sets the verbosity of the logging | 25 = Warnings & Above |
| STORAGE_EMULATOR_HOST | Sets the GCS reader to test mode | _Empty_ |