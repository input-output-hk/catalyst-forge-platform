# App XRD Schema

```yaml
apiVersion: apiextensions.crossplane.io/v1
kind: CompositeResourceDefinition
metadata:
  name: apps.forge.projectcatalyst.io
spec:
  group: forge.projectcatalyst.io
  names:
    kind: App
    plural: apps
  claimNames:
    kind: AppClaim
    plural: appclaims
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
                description: "Container image in format 'registry/repository:tag'"
                pattern: '^[a-z0-9]+((\.|_|__|-+)[a-z0-9]+)*(\/[a-z0-9]+((\.|_|__|-+)[a-z0-9]+)*)*:[a-zA-Z0-9_][a-zA-Z0-9._-]{0,127}$'
              replicas:
                type: integer
                description: "Desired number of replicas (overridden by HPA when autoscaling enabled)"
                minimum: 1
                maximum: 100
                default: 3
              resources:
                type: object
                description: "CPU and memory resource requirements"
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
              autoscaling:
                type: object
                description: "Horizontal Pod Autoscaler configuration"
                properties:
                  enabled:
                    type: boolean
                    default: false
                  minReplicas:
                    type: integer
                    minimum: 1
                    maximum: 100
                  maxReplicas:
                    type: integer
                    minimum: 1
                    maximum: 100
                  targetCPUUtilization:
                    type: integer
                    minimum: 1
                    maximum: 100
                    default: 80
              port:
                type: integer
                description: "Container port for HTTP traffic"
                minimum: 1
                maximum: 65535
                default: 8080
              probes:
                type: object
                description: "Liveness and readiness probe configuration"
                properties:
                  liveness:
                    type: object
                    properties:
                      path:
                        type: string
                        default: "/health"
                      initialDelaySeconds:
                        type: integer
                        minimum: 0
                        default: 30
                      periodSeconds:
                        type: integer
                        minimum: 1
                        default: 10
                  readiness:
                    type: object
                    properties:
                      path:
                        type: string
                        default: "/ready"
                      initialDelaySeconds:
                        type: integer
                        minimum: 0
                        default: 10
                      periodSeconds:
                        type: integer
                        minimum: 1
                        default: 5
              env:
                type: array
                description: "Environment variables (supports valueFrom for references)"
                items:
                  type: object
                  properties:
                    name:
                      type: string
                    value:
                      type: string
                    valueFrom:
                      type: object
                      properties:
                        secretKeyRef:
                          type: object
                          properties:
                            name:
                              type: string
                            key:
                              type: string
                        configMapKeyRef:
                          type: object
                          properties:
                            name:
                              type: string
                            key:
                              type: string
            required:
            - image
          status:
            type: object
            properties:
              replicas:
                type: integer
                description: "Current number of running replicas"
              availableReplicas:
                type: integer
                description: "Number of available replicas"
              serviceUrl:
                type: string
                description: "Internal service URL for accessing the application"
              conditions:
                type: array
                items:
                  type: object
                  properties:
                    type:
                      type: string
                    status:
                      type: string
                    lastTransitionTime:
                      type: string
                      format: date-time
                    reason:
                      type: string
                    message:
                      type: string
```
