# Storage XRD Schema

```yaml
apiVersion: apiextensions.crossplane.io/v1
kind: CompositeResourceDefinition
metadata:
  name: storage.forge.projectcatalyst.io
spec:
  group: forge.projectcatalyst.io
  names:
    kind: Storage
    plural: storage
  claimNames:
    kind: StorageClaim
    plural: storageclaims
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
              size:
                type: string
                description: "Storage size (e.g., '10Gi', '1Ti')"
                pattern: '^[0-9]+(Mi|Gi|Ti)$'
              storageClass:
                type: string
                description: "Storage class (resolved from EnvironmentConfig if omitted)"
              accessModes:
                type: array
                description: "Volume access modes"
                items:
                  type: string
                  enum: ["ReadWriteOnce", "ReadOnlyMany", "ReadWriteMany"]
                default: ["ReadWriteOnce"]
              backup:
                type: object
                description: "Backup configuration"
                properties:
                  enabled:
                    type: boolean
                    default: false
                  schedule:
                    type: string
                    description: "Backup schedule (cron syntax)"
                  retentionPolicy:
                    type: object
                    properties:
                      keepDaily:
                        type: integer
                        minimum: 0
                        default: 7
                      keepWeekly:
                        type: integer
                        minimum: 0
                        default: 4
                      keepMonthly:
                        type: integer
                        minimum: 0
                        default: 3
              volumeMode:
                type: string
                enum: ["Filesystem", "Block"]
                default: "Filesystem"
            required:
            - size
          status:
            type: object
            properties:
              pvcName:
                type: string
                description: "Created PVC name"
              capacity:
                type: string
                description: "Actual provisioned capacity"
              phase:
                type: string
                description: "PVC phase (Pending, Bound, Lost)"
              lastBackupTime:
                type: string
                format: date-time
              conditions:
                type: array
                items:
                  type: object
```
