# Config XRD Schema

```yaml
apiVersion: apiextensions.crossplane.io/v1
kind: CompositeResourceDefinition
metadata:
  name: configs.forge.projectcatalyst.io
spec:
  group: forge.projectcatalyst.io
  names:
    kind: Config
    plural: configs
  claimNames:
    kind: ConfigClaim
    plural: configclaims
  versions:
  - name: v1alpha1
    served: true
    referenceable: true
    schema:
      openAPIV3Schema:
        type: object
        properties:
          spec:
            type: object
            properties:
              configs:
                type: array
                description: "ConfigMap entries to create"
                items:
                  type: object
                  properties:
                    name:
                      type: string
                      description: "ConfigMap name"
                    data:
                      type: object
                      description: "Key-value pairs (string values only)"
                      additionalProperties:
                        type: string
                    binaryData:
                      type: object
                      description: "Binary data (base64-encoded)"
                      additionalProperties:
                        type: string
            required:
            - configs
          status:
            type: object
            properties:
              createdConfigMaps:
                type: array
                description: "List of created ConfigMap names"
                items:
                  type: string
              conditions:
                type: array
                items:
                  type: object
```
