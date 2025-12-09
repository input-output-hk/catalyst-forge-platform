# Network XRD Schema

```yaml
apiVersion: apiextensions.crossplane.io/v1
kind: CompositeResourceDefinition
metadata:
  name: networks.forge.projectcatalyst.io
spec:
  group: forge.projectcatalyst.io
  names:
    kind: Network
    plural: networks
  claimNames:
    kind: NetworkClaim
    plural: networkclaims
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
              selector:
                type: object
                description: "Label selector for backend pods"
                additionalProperties:
                  type: string
              port:
                type: integer
                description: "Service port (frontend)"
                minimum: 1
                maximum: 65535
                default: 80
              targetPort:
                type: integer
                description: "Pod port (backend)"
                minimum: 1
                maximum: 65535
                default: 8080
              ingress:
                type: object
                description: "Ingress/Gateway configuration"
                properties:
                  enabled:
                    type: boolean
                    default: false
                  hostname:
                    type: string
                    description: "DNS hostname (e.g., 'api.example.com')"
                    pattern: '^[a-z0-9]([-a-z0-9]*[a-z0-9])?(\.[a-z0-9]([-a-z0-9]*[a-z0-9])?)*$'
                  paths:
                    type: array
                    description: "Path-based routing rules"
                    items:
                      type: object
                      properties:
                        path:
                          type: string
                          default: "/"
                        pathType:
                          type: string
                          enum: ["Exact", "Prefix"]
                          default: "Prefix"
                  tls:
                    type: object
                    properties:
                      enabled:
                        type: boolean
                        default: true
                      secretName:
                        type: string
                        description: "TLS certificate secret (auto-generated via cert-manager if omitted)"
              serviceType:
                type: string
                description: "Kubernetes Service type"
                enum: ["ClusterIP", "LoadBalancer"]
                default: "ClusterIP"
              sessionAffinity:
                type: string
                enum: ["None", "ClientIP"]
                default: "None"
            required:
            - selector
          status:
            type: object
            properties:
              serviceUrl:
                type: string
                description: "Internal service URL (ClusterIP)"
              externalUrl:
                type: string
                description: "External URL (if ingress enabled)"
              loadBalancerIP:
                type: string
                description: "LoadBalancer IP (if serviceType: LoadBalancer)"
              conditions:
                type: array
                items:
                  type: object
```
