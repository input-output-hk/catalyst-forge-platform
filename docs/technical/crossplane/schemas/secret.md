# Secret XRD Schema

```yaml
apiVersion: apiextensions.crossplane.io/v1
kind: CompositeResourceDefinition
metadata:
  name: secrets.forge.projectcatalyst.io
spec:
  group: forge.projectcatalyst.io
  names:
    kind: Secret
    plural: secrets
  claimNames:
    kind: SecretClaim
    plural: secretclaims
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
              secretStore:
                type: string
                description: "SecretStore reference (resolved from EnvironmentConfig if omitted)"
              secrets:
                type: array
                description: "Secret entries to synchronize"
                items:
                  type: object
                  properties:
                    name:
                      type: string
                      description: "Kubernetes Secret name to create"
                    remoteRef:
                      type: object
                      description: "External secret reference"
                      properties:
                        key:
                          type: string
                          description: "Secret key in external provider"
                        property:
                          type: string
                          description: "Property within secret (for JSON secrets)"
                    data:
                      type: array
                      description: "Multiple keys from same external secret"
                      items:
                        type: object
                        properties:
                          secretKey:
                            type: string
                            description: "Kubernetes Secret key"
                          remoteRef:
                            type: object
                            properties:
                              key:
                                type: string
                              property:
                                type: string
              refreshInterval:
                type: string
                description: "Secret refresh interval (e.g., '1h', '5m')"
                pattern: '^[0-9]+(s|m|h)$'
                default: "1h"
            required:
            - secrets
          status:
            type: object
            properties:
              syncedSecrets:
                type: array
                description: "List of synchronized secret names"
                items:
                  type: string
              lastSyncTime:
                type: string
                format: date-time
              conditions:
                type: array
                items:
                  type: object
```
