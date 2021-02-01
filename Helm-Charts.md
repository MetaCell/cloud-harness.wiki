Helm Charts are used to define custom application deployments. 

### 1️⃣ To create an empty Chart run:

- `helm create NAME [flags]`

This will create the following structure

<img width="1181" alt="Screenshot 2019-09-03 at 6 01 20 PM" src="https://user-images.githubusercontent.com/32278395/64208292-e67d2480-ce74-11e9-9e51-00bacfd80145.png">

### 2️⃣ To deploy the chart

- `helm upgrade NAME ./NAME --namespace NAME  --install --force --reset-values`

This will deploy all the files inside `./templates`.

### 3️⃣ Go Template Engine

- To bring parameters from `Value.yml` to files inside templates folder, use `{{ .Values.app1.value1.param1 }}`

```yaml
// ./values.yaml
app1:
  value1:
    param1: 22
```

- To add quotes to the parameter use:

`{{ .Values.app1.value1.param1 | quote }}`

- To include code with an `if` clause use:

```yaml
{{- if .Values.apps.elasticsearch.enabled }}
  # This code will be present in the final deployment only if Values.apps.elasticsearch.enabled == true
{{- end }}
```

- Parameters related to the deployment are present in *Release*: 

`{{ .Release.Namespace }}`

- Define variables: 

`{{- $domain := .Values.domain }}`

- Print with:

`{{- printf "%s %s %s" .Values.value1 .Values.value2 .Values.value3 }}`