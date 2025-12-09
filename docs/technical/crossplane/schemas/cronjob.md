# CronJob XRD Schema

```yaml
apiVersion: apiextensions.crossplane.io/v1
kind: CompositeResourceDefinition
metadata:
  name: cronjobs.forge.projectcatalyst.io
spec:
  group: forge.projectcatalyst.io
  names:
    kind: CronJob
    plural: cronjobs
  claimNames:
    kind: CronJobClaim
    plural: cronjobclaims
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
              schedule:
                type: string
                description: "Cron schedule (e.g., '0 2 * * *')"
              timezone:
                type: string
                description: "IANA timezone (e.g., 'America/Los_Angeles')"
                default: "UTC"
              image:
                type: string
                pattern: '^[a-z0-9]+((\.|_|__|-+)[a-z0-9]+)*(\/[a-z0-9]+((\.|_|__|-+)[a-z0-9]+)*)*:[a-zA-Z0-9_][a-zA-Z0-9._-]{0,127}$'
              command:
                type: array
                items:
                  type: string
              args:
                type: array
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
                      memory:
                        type: string
                  limits:
                    type: object
                    properties:
                      cpu:
                        type: string
                      memory:
                        type: string
              concurrencyPolicy:
                type: string
                description: "How to handle concurrent job executions"
                enum: ["Allow", "Forbid", "Replace"]
                default: "Forbid"
              successfulJobsHistoryLimit:
                type: integer
                description: "Number of successful job history to retain"
                minimum: 0
                maximum: 10
                default: 3
              failedJobsHistoryLimit:
                type: integer
                description: "Number of failed job history to retain"
                minimum: 0
                maximum: 10
                default: 1
              suspend:
                type: boolean
                description: "Suspend scheduled execution (does not affect running jobs)"
                default: false
              startingDeadlineSeconds:
                type: integer
                description: "Deadline for starting job if schedule is missed"
                minimum: 0
              jobTemplate:
                type: object
                description: "Job template (inherits Job XRD schema subset)"
                properties:
                  backoffLimit:
                    type: integer
                    minimum: 0
                    default: 3
                  activeDeadlineSeconds:
                    type: integer
                    minimum: 60
                  restartPolicy:
                    type: string
                    enum: ["Never", "OnFailure"]
                    default: "OnFailure"
              env:
                type: array
                items:
                  type: object
            required:
            - schedule
            - image
          status:
            type: object
            properties:
              lastScheduleTime:
                type: string
                format: date-time
              lastSuccessfulTime:
                type: string
                format: date-time
              active:
                type: integer
                description: "Number of currently running jobs"
              conditions:
                type: array
                items:
                  type: object
```
