# delta-table-spark-service

![Version: 0.0.4](https://img.shields.io/badge/Version-0.0.4-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square)

A Helm chart for deploying Spark Applications on Kubernetes using Spark Operator

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| annotations | object | `{}` |  |
| applicationType | string | `"sparkApplication"` |  |
| arguments | list | `[]` |  |
| batchScheduler | string | `""` |  |
| batchSchedulerOptions | object | `{}` |  |
| deps.excludePackages | list | `[]` |  |
| deps.files | list | `[]` |  |
| deps.ivySettings | string | `""` |  |
| deps.jars | list | `[]` |  |
| deps.packages | list | `[]` |  |
| deps.pyFiles | list | `[]` |  |
| deps.repositories | list | `[]` |  |
| driver.affinity | object | `{}` |  |
| driver.annotations | object | `{}` |  |
| driver.configMaps | list | `[]` |  |
| driver.coreLimit | string | `""` |  |
| driver.cores | int | `1` |  |
| driver.env | list | `[]` |  |
| driver.envFrom | list | `[]` |  |
| driver.envSecretKeyRefs | object | `{}` |  |
| driver.envVars | object | `{}` |  |
| driver.gpu | object | `{}` |  |
| driver.initContainers | list | `[]` |  |
| driver.javaOptions | string | `""` |  |
| driver.labels | object | `{}` |  |
| driver.memory | string | `"512m"` |  |
| driver.memoryOverhead | string | `""` |  |
| driver.nodeSelector | object | `{}` |  |
| driver.podName | string | `""` |  |
| driver.podSecurityContext | object | `{}` |  |
| driver.secrets | list | `[]` |  |
| driver.securityContext | object | `{}` |  |
| driver.serviceAccount | string | `""` |  |
| driver.sidecars | list | `[]` |  |
| driver.terminationGracePeriodSeconds | int | `30` |  |
| driver.tolerations | list | `[]` |  |
| driver.volumeMounts | list | `[]` |  |
| driverIngressOptions | list | `[]` |  |
| dynamicAllocation.enabled | bool | `false` |  |
| dynamicAllocation.initialExecutors | int | `2` |  |
| dynamicAllocation.maxExecutors | int | `10` |  |
| dynamicAllocation.minExecutors | int | `2` |  |
| dynamicAllocation.shuffleTrackingTimeout | string | `""` |  |
| executor.affinity | object | `{}` |  |
| executor.annotations | object | `{}` |  |
| executor.configMaps | list | `[]` |  |
| executor.coreLimit | string | `""` |  |
| executor.coreRequest | string | `""` |  |
| executor.cores | int | `1` |  |
| executor.deleteOnTermination | bool | `true` |  |
| executor.env | list | `[]` |  |
| executor.envFrom | list | `[]` |  |
| executor.envSecretKeyRefs | object | `{}` |  |
| executor.envVars | object | `{}` |  |
| executor.gpu | object | `{}` |  |
| executor.initContainers | list | `[]` |  |
| executor.instances | int | `2` |  |
| executor.javaOptions | string | `""` |  |
| executor.labels | object | `{}` |  |
| executor.memory | string | `"512m"` |  |
| executor.memoryOverhead | string | `""` |  |
| executor.nodeSelector | object | `{}` |  |
| executor.podSecurityContext | object | `{}` |  |
| executor.secrets | list | `[]` |  |
| executor.securityContext | object | `{}` |  |
| executor.serviceAccount | string | `""` |  |
| executor.sidecars | list | `[]` |  |
| executor.terminationGracePeriodSeconds | int | `30` |  |
| executor.tolerations | list | `[]` |  |
| executor.volumeMounts | list | `[]` |  |
| extraManifests | list | `[]` |  |
| fullnameOverride | string | `""` |  |
| hadoopConf | object | `{}` |  |
| hadoopConfigMap | string | `""` |  |
| image.pullPolicy | string | `"IfNotPresent"` |  |
| image.repository | string | `"gcr.io/spark-operator/spark"` |  |
| image.tag | string | `"v3.5.0"` |  |
| imagePullSecrets | list | `[]` |  |
| labels | object | `{}` |  |
| mainApplicationFile | string | `""` |  |
| mainClass | string | `""` |  |
| memoryOverheadFactor | string | `""` |  |
| mode | string | `"cluster"` |  |
| monitoring.enabled | bool | `false` |  |
| monitoring.exposeDriverMetrics | bool | `true` |  |
| monitoring.exposeExecutorMetrics | bool | `true` |  |
| monitoring.metricsProperties | string | `""` |  |
| monitoring.prometheus.configFile | string | `""` |  |
| monitoring.prometheus.jmxExporterJar | string | `"/prometheus/jmx_prometheus_javaagent-0.17.0.jar"` |  |
| monitoring.prometheus.port | int | `8090` |  |
| nameOverride | string | `""` |  |
| nodeSelector | object | `{}` |  |
| proxyUser | string | `""` |  |
| pythonVersion | string | `""` |  |
| restartPolicy.onFailureRetries | string | `""` |  |
| restartPolicy.onFailureRetryInterval | string | `""` |  |
| restartPolicy.onSubmissionFailureRetries | string | `""` |  |
| restartPolicy.onSubmissionFailureRetryInterval | string | `""` |  |
| restartPolicy.type | string | `"Never"` |  |
| schedule.concurrencyPolicy | string | `"Forbid"` |  |
| schedule.cron | string | `"0 0 * * *"` |  |
| schedule.failedRunHistoryLimit | int | `1` |  |
| schedule.successfulRunHistoryLimit | int | `3` |  |
| schedule.suspend | bool | `false` |  |
| sparkConf | object | `{}` |  |
| sparkConfigMap | string | `""` |  |
| sparkUIOptions.enabled | bool | `false` |  |
| sparkUIOptions.ingressAnnotations | object | `{}` |  |
| sparkUIOptions.ingressTLS | list | `[]` |  |
| sparkUIOptions.serviceAnnotations | object | `{}` |  |
| sparkUIOptions.servicePort | int | `4040` |  |
| sparkUIOptions.servicePortName | string | `"spark-ui"` |  |
| sparkUIOptions.serviceType | string | `"ClusterIP"` |  |
| sparkVersion | string | `"3.5.5"` |  |
| timeToLiveSeconds | string | `""` |  |
| type | string | `"Python"` |  |
| volumes | list | `[]` |  |

----------------------------------------------
Autogenerated from chart metadata using [helm-docs v1.14.2](https://github.com/norwoodj/helm-docs/releases/v1.14.2)
