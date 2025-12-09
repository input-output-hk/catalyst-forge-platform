# Database XRD Schema

```yaml
apiVersion: apiextensions.crossplane.io/v1
kind: CompositeResourceDefinition
metadata:
  name: databases.forge.projectcatalyst.io
spec:
  group: forge.projectcatalyst.io
  names:
    kind: Database
    plural: databases
  claimNames:
    kind: DatabaseClaim
    plural: databaseclaims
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
              engine:
                type: string
                description: "Database engine"
                enum: ["postgres", "mysql", "mariadb"]
              version:
                type: string
                description: "Engine version (e.g., '15' for postgres, '8.0' for mysql)"
              size:
                type: string
                description: "Instance size tier"
                enum: ["small", "medium", "large", "xlarge"]
                default: "small"
              storage:
                type: object
                properties:
                  size:
                    type: string
                    description: "Storage size"
                    pattern: '^[0-9]+(Gi|Ti)$'
                    default: "20Gi"
                  type:
                    type: string
                    description: "Storage type (AWS: gp3, io1, etc.)"
                    enum: ["gp3", "io1", "io2"]
                    default: "gp3"
                  iops:
                    type: integer
                    description: "Provisioned IOPS (for io1/io2 storage types)"
                    minimum: 1000
              backup:
                type: object
                properties:
                  enabled:
                    type: boolean
                    default: true
                  retentionDays:
                    type: integer
                    minimum: 1
                    maximum: 35
                    default: 7
                  preferredWindow:
                    type: string
                    description: "Backup window (format: 'HH:MM-HH:MM')"
                    pattern: '^([0-1][0-9]|2[0-3]):[0-5][0-9]-([0-1][0-9]|2[0-3]):[0-5][0-9]$'
              maintenance:
                type: object
                properties:
                  preferredWindow:
                    type: string
                    description: "Maintenance window (format: 'ddd:HH:MM-ddd:HH:MM')"
                    pattern: '^(mon|tue|wed|thu|fri|sat|sun):([0-1][0-9]|2[0-3]):[0-5][0-9]-(mon|tue|wed|thu|fri|sat|sun):([0-1][0-9]|2[0-3]):[0-5][0-9]$'
              highAvailability:
                type: boolean
                description: "Enable multi-AZ deployment (production)"
                default: false
              deletionProtection:
                type: boolean
                description: "Prevent accidental deletion"
                default: true
              parameters:
                type: object
                description: "Engine-specific parameters"
                additionalProperties:
                  type: string
            required:
            - engine
            - version
          status:
            type: object
            properties:
              endpoint:
                type: string
                description: "Database connection endpoint"
              port:
                type: integer
                description: "Database port"
              databaseName:
                type: string
                description: "Initial database name"
              phase:
                type: string
                description: "Database phase (Provisioning, Available, etc.)"
              conditions:
                type: array
                items:
                  type: object
```
