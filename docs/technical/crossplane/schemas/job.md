# Job XRD Schema

```yaml
apiVersion: apiextensions.crossplane.io/v1
kind: CompositeResourceDefinition
metadata:
  name: jobs.forge.projectcatalyst.io
spec:
  group: forge.projectcatalyst.io
  names:
    kind: Job
    plural: jobs
  claimNames:
    kind: JobClaim
    plural: jobclaims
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
              command:
                type: array
                description: "Command to execute (overrides container entrypoint)"
                items:
                  type: string
              args:
                type: array
                description: "Arguments to command"
                items:
                  type: string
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
              backoffLimit:
                type: integer
                description: "Number of retries before marking job as failed"
                minimum: 0
                maximum: 10
                default: 3
              activeDeadlineSeconds:
                type: integer
                description: "Maximum execution time in seconds (job fails if exceeded)"
                minimum: 60
                maximum: 86400
              completions:
                type: integer
                description: "Number of successful completions required"
                minimum: 1
                default: 1
              parallelism:
                type: integer
                description: "Number of pods to run in parallel"
                minimum: 1
                default: 1
              restartPolicy:
                type: string
                enum: ["Never", "OnFailure"]
                default: "OnFailure"
              env:
                type: array
                items:
                  type: object
            required:
            - image
          status:
            type: object
            properties:
              succeeded:
                type: integer
                description: "Number of successfully completed pods"
              failed:
                type: integer
                description: "Number of failed pods"
              active:
                type: integer
                description: "Number of actively running pods"
              completionTime:
                type: string
                format: date-time
              conditions:
                type: array
                items:
                  type: object
```
