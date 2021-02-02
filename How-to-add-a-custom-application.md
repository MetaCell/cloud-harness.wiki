1. Add the application inside `applications/[APPLICATION_NAME]` with a Dockerfile in it
1. Define *deploy/values.yaml* inside the file in order to specify custom values for the application
1. (optional) define specific helm templates on *deploy/values.yaml*
1. Run `harness-deployment`
1. Define the helm templates for the application inside `deploy/templates`. In the helm template, it is recommended to use the automatically generated values `helm/ch/values.yaml`

See more about the Helm chart installation in the specific [README](utilities/cloudharness-deploy/README.md).