# StatefulApp XRD Schema

```yaml
apiVersion: apiextensions.crossplane.io/v1
kind: CompositeResourceDefinition
metadata:
  name: statefulapps.forge.projectcatalyst.io
spec:
  group: forge.projectcatalyst.io
  names:
    kind: StatefulApp
    plural: statefulapps
  claimNames:
    kind: StatefulAppClaim
    plural: statefulappclaims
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
              image:
                type: string
                pattern: '^[a-z0-9]+((\.|_|__|-+)[a-z0-9]+)*(\/[a-z0-9]+((\.|_|__|-+)[a-z0-9]+)*)*:[a-zA-Z0-9_][a-zA-Z0-9._-]{0,127}$'
              replicas:
                type: integer
                description: "Desired number of replicas (scaling is ordered)"
                minimum: 1
                maximum: 100
                default: 3
              resources:
                type: object
                properties:
                  requests:
                    type: object
                    properties:
                      cpu:
                        type: string
                        pattern: '^[0-9]+m?$'
                      memory:
                        type: string
                        pattern: '^[0-9]+(Mi|Gi)$'
                  limits:
                    type: object
                    properties:
                      cpu:
                        type: string
                        pattern: '^[0-9]+m?$'
                      memory:
                        type: string
                        pattern: '^[0-9]+(Mi|Gi)$'
              persistence:
                type: object
                description: "Persistent volume configuration (one PVC per replica)"
                properties:
                  enabled:
                    type: boolean
                    default: true
                  size:
                    type: string
                    description: "Storage size per replica"
                    pattern: '^[0-9]+(Mi|Gi|Ti)$'
                    default: "10Gi"
                  storageClass:
                    type: string
                    description: "Storage class (resolved from EnvironmentConfig if omitted)"
                  mountPath:
                    type: string
                    description: "Container mount path for persistent volume"
                    default: "/data"
              port:
                type: integer
                minimum: 1
                maximum: 65535
                default: 8080
              serviceName:
                type: string
                description: "Name for headless service (defaults to XR name)"
              updateStrategy:
                type: string
                description: "StatefulSet update strategy"
                enum: ["RollingUpdate", "OnDelete"]
                default: "RollingUpdate"
              env:
                type: array
                items:
                  type: object
                  properties:
                    name:
                      type: string
                    value:
                      type: string
                    valueFrom:
                      type: object
            required:
            - image
          status:
            type: object
            properties:
              replicas:
                type: integer
              readyReplicas:
                type: integer
              currentRevision:
                type: string
              headlessServiceUrl:
                type: string
                description: "DNS name for headless service (for StatefulSet pod discovery)"
              conditions:
                type: array
                items:
                  type: object
```
