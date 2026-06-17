# TNF Use Case

## Use Case Environment

**Where:** BM servers in HPE CIC datacenter based in Geneva
**Server Type:** 2 x ProLiant DL380 Gen9

iLO Server 01: https://10.6.186.19/        
iLO Server 01: https://10.6.186.20/

Target OpenShift version: 4.22.0

## DNS records

api.tnf.rh.hpecic.net = 10.6.187.170   
*.apps.tnf.rh.hpecic.net = 10.6.187.171   
node01.tnf.rh.hpecic.net = 10.6.187.172   
node02.tnf.rh.hpecic.net = 10.6.187.173      

## Documentation

Official documentation: https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/installing_a_two_node_openshift_cluster/two-node-with-fencing#installing-two-node-fencing


## Deployment files for ABI installation method

* install-config.yaml
```
apiVersion: v1
baseDomain: rh.hpecic.net
controlPlane:
  name: master
  replicas: 2
  fencing:
    credentials:
      - hostname: node01.tnf.rh.hpecic.net
        address: redfish+https://10.6.186.19/redfish/v1/Systems/1
        username: rh
        password: <password>
        certificateVerification: Disabled
      - hostname: node02.tnf.rh.hpecic.net
        address: redfish+https://10.6.186.20/redfish/v1/Systems/1
        username: rh
        password: <password>
        certificateVerification: Disabled
compute:
- name: worker
  replicas: 0
metadata:
  name: tnf
networking:
  clusterNetwork:
  - cidr: 10.128.0.0/14
    hostPrefix: 23
  networkType: OVNKubernetes
  machineNetwork:
  - cidr: 10.6.187.0/24
  serviceNetwork:
  - 172.30.0.0/16
platform:
  baremetal:
    apiVIPs:
    - 10.6.187.170
    ingressVIPs:
    - 10.6.187.171
pullSecret: '<pull_secret>'
sshKey: '<ssh_public_key>'
```

* agent-config.yaml
```
apiVersion: v1beta1
metadata:
  name: tnf
rendezvousIP: 10.6.187.172
additionalNTPSources:
- 10.11.0.10
hosts:
- hostname: node01.tnf.rh.hpecic.net
  role: master
  interfaces:
  - name: eno49
    macAddress: e0:07:1b:70:87:a0
  networkConfig:
    interfaces:
    - name: eno49
      type: ethernet
      state: up
      ipv4:
        enabled: true
        dhcp: false
        address:
        - ip: 10.6.187.172
          prefix-length: 24
      ipv6:
        enabled: false
    dns-resolver:
      config:
        server:
        - 10.6.186.5
    routes:
      config:
      - destination: 0.0.0.0/0
        next-hop-address: 10.6.187.1
        next-hop-interface: eno49
        table-id: 254
- hostname: master-1
  role: master
  interfaces:
  - name: eno49
    macAddress: e0:07:1b:67:72:20
  networkConfig:
    interfaces:
    - name: eno49
      type: ethernet
      state: up
      ipv4:
        enabled: true
        dhcp: false
        address:
        - ip: 10.6.187.173
          prefix-length: 24
      ipv6:
        enabled: false
    dns-resolver:
      config:
        server:
        - 10.6.186.5
    routes:
      config:
      - destination: 0.0.0.0/0
        next-hop-address: 10.6.187.1
        next-hop-interface: eno49
        table-id: 254
```

## Deployment commands

```
sudo dnf install /usr/bin/nmstatectl -y

mkdir abi

cp install-config.yaml agent-config.yaml abi/

openshift-install --dir abi/ agent create image
```

![abi-image](images/abi-image-creation.png)

![install01](images/install01.png)

![install02](images/install02.png)

![install03](images/install03.png)

![install04](images/install04.png)


## Post configuration

### Bare Metal Host Configuration

```
apiVersion: metal3.io/v1alpha1
kind: BareMetalHost
metadata:
  name: node01.tnf.rh.hpecic.net
  namespace: openshift-machine-api
spec:
  hardwareProfile: unknown
  automatedCleaningMode: metadata
  architecture: x86_64
  online: true
  userData:
    name: master-user-data-managed
    namespace: openshift-machine-api
  bootMode: UEFI
  bootMACAddress: 'e0:07:1b:70:87:a0'
  bmc:
    address: 'redfish-virtualmedia://10.6.186.19/redfish/v1/Systems/1'
    credentialsName: node01.tnf.rh.hpecic.net-bmc-secret
    disableCertificateVerification: true
```

```
apiVersion: metal3.io/v1alpha1
kind: BareMetalHost
metadata:
  name: node02.tnf.rh.hpecic.net
  namespace: openshift-machine-api
spec:
  hardwareProfile: unknown
  automatedCleaningMode: metadata
  architecture: x86_64
  online: true
  userData:
    name: master-user-data-managed
    namespace: openshift-machine-api
  bootMode: UEFI
  bootMACAddress: 'e0:07:1b:67:72:20'
  bmc:
    address: 'redfish-virtualmedia://10.6.186.20/redfish/v1/Systems/1'
    credentialsName: node02.tnf.rh.hpecic.net-bmc-secret
    disableCertificateVerification: true
```

### Fencing configuration

* Edit **fencing-credentials-node01.tnf.rh.hpecic.net** & **fencing-credentials-node02.tnf.rh.hpecic.net** in openshift-etcd namespace

> [!WARNING]
> **Redfish configuration** Ensure your redfish URL is like that: **"redfish+https://10.6.186.20/redfish/v1/Systems/1**"


![fencing](images/fencing.png)


## Chech Status

```
oc debug node/node01.tnf.rh.hpecic.net -- chroot /host pcs status
Starting pod/node01tnfrhhpecicnet-debug-zgbdc ...
To use host binaries, run `chroot /host`. Instead, if you need to access host namespaces, run `nsenter -a -t 1`.
Cluster name: TNF
Cluster Summary:
  * Stack: corosync (Pacemaker is running)
  * Current DC: node02.tnf.rh.hpecic.net (version 2.1.10-2.el9-5693eaeee) - partition with quorum
  * Last updated: Wed Jun 10 08:57:43 2026 on node01.tnf.rh.hpecic.net
  * Last change:  Wed Jun 10 08:57:29 2026 by root via root on node01.tnf.rh.hpecic.net
  * 2 nodes configured
  * 6 resource instances configured

Node List:
  * Online: [ node01.tnf.rh.hpecic.net node02.tnf.rh.hpecic.net ]

Full List of Resources:
  * Clone Set: kubelet-clone [kubelet]:
    * Started: [ node01.tnf.rh.hpecic.net node02.tnf.rh.hpecic.net ]
  * node01.tnf.rh.hpecic.net_redfish    (stonith:fence_redfish):         Started node02.tnf.rh.hpecic.net
  * node02.tnf.rh.hpecic.net_redfish    (stonith:fence_redfish):         Started node02.tnf.rh.hpecic.net
  * Clone Set: etcd-clone [etcd]:
    * Started: [ node01.tnf.rh.hpecic.net node02.tnf.rh.hpecic.net ]

Daemon Status:
  corosync: active/enabled
  pacemaker: active/enabled
  pcsd: active/enabled
```

```
oc get nodes
NAME                       STATUS   ROLES                         AGE   VERSION
node01.tnf.rh.hpecic.net   Ready    control-plane,master,worker   16h   v1.35.5
node02.tnf.rh.hpecic.net   Ready    control-plane,master,worker   16h   v1.35.5
```

```
oc get co
NAME                                       VERSION   AVAILABLE   PROGRESSING   DEGRADED   SINCE   MESSAGE
authentication                             4.22.0    True        False         False      16h     
baremetal                                  4.22.0    True        False         False      16h     
cloud-controller-manager                   4.22.0    True        False         False      16h     
cloud-credential                           4.22.0    True        False         False      17h     
cluster-api                                4.22.0    True        False         False      16h     
cluster-autoscaler                         4.22.0    True        False         False      16h     
config-operator                            4.22.0    True        False         False      16h     
console                                    4.22.0    True        False         False      16h     
control-plane-machine-set                  4.22.0    True        False         False      16h     
csi-snapshot-controller                    4.22.0    True        False         False      17m     
dns                                        4.22.0    True        False         False      16h     
etcd                                       4.22.0    True        False         False      61m     
image-registry                             4.22.0    True        False         False      16h     
ingress                                    4.22.0    True        False         False      16h     
insights                                   4.22.0    True        False         False      16h     
kube-apiserver                             4.22.0    True        False         False      16h     
kube-controller-manager                    4.22.0    True        False         False      16h     
kube-scheduler                             4.22.0    True        False         False      16h     
kube-storage-version-migrator              4.22.0    True        False         False      17m     
machine-api                                4.22.0    True        False         False      16h     
machine-approver                           4.22.0    True        False         False      16h     
machine-config                             4.22.0    True        False         False      16h     
marketplace                                4.22.0    True        False         False      16h     
monitoring                                 4.22.0    True        False         False      15h     
network                                    4.22.0    True        False         False      16h     
node-tuning                                4.22.0    True        False         False      16h     
olm                                        4.22.0    True        False         False      15m     
openshift-apiserver                        4.22.0    True        False         False      13m     
openshift-controller-manager               4.22.0    True        False         False      16h     
openshift-samples                          4.22.0    True        False         False      16h     
operator-lifecycle-manager                 4.22.0    True        False         False      16h     
operator-lifecycle-manager-catalog         4.22.0    True        False         False      16h     
operator-lifecycle-manager-packageserver   4.22.0    True        False         False      16h     
service-ca                                 4.22.0    True        False         False      16h     
storage                                    4.22.0    True        False         False      16h  
```


## LinBit Configuration

1. Install Linstor Operator available in the OpenShift Software Catalog

![fencing](images/linstor-operator.png)

2. Create Linstor configuration file with Linstor account to access to private repository

```
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: linbit-sds
resources:
  - https://charts.linstor.io/static/v2.10.7.yaml
generatorOptions:
  disableNameSuffixHash: true
secretGenerator:
  - name: drbdio-pull-secret
    type: kubernetes.io/dockerconfigjson
    literals:
      - .dockerconfigjson={"auths":{"drbd.io":{"username":"LINBIT_USER","password":"LINBIT_PWD"}}}
```

```
oc apply -k .
```

3. Create a MachineConfig file to allow DRDB in RHCOS

```
apiVersion: machineconfiguration.openshift.io/v1
kind: MachineConfig
metadata:
  labels:
    machineconfiguration.openshift.io/role: worker
  name: 99-worker-drbd-load-master
spec:
  config:
    ignition:
      version: 3.2.0
    storage:
      files:
        - contents:
            source: 'data:,drbd'
          mode: 420
          overwrite: true
          path: /etc/modules-load.d/drbd.conf
```

4. Create the specific loader and LinstorSatelliteConfiguration for your OpenShift version

```
oc adm release info --image-for=driver-toolkit
quay.io/openshift-release-dev/ocp-v4.0-art-dev@sha256:87941abc4ee4070fd8deefffa8c47d85e75fbd4d4de959efcce84e085029813b
```

```
apiVersion: piraeus.io/v1
kind: LinstorSatelliteConfiguration
metadata:
  name: openshift-loader-override
spec:
  podTemplate:
    spec:
      initContainers:
        - args:
            - |
              mkdir -p /container/usr/src
              cp -avt /container/usr/src /usr/src/kernels/*
          command:
            - /bin/sh
            - '-c'
          image: 'quay.io/openshift-release-dev/ocp-v4.0-art-dev@sha256:87941abc4ee4070fd8deefffa8c47d85e75fbd4d4de959efcce84e085029813b'
          name: kernel-header-copy
          securityContext:
            privileged: true
          volumeMounts:
            - mountPath: /container/usr/src
              name: usr-src
        - env:
            - name: LB_HOW
              value: compile
            - name: LB_KEEP
              value: keep
            - name: KDIR
              value: /usr/src/5.14.0-687.11.1.el9_8.x86_64
          name: drbd-module-loader
          securityContext:
            privileged: true
          volumeMounts:
            - mountPath: /usr/src
              name: usr-src
      volumes:
        - emptyDir: {}
          name: usr-src
```

5. Create your LinstorCluster

```
apiVersion: piraeus.io/v1
kind: LinstorCluster
metadata:
  name: linstorcluster
spec:
  nodeSelector:
    node-role.kubernetes.io/worker: ""
```

Check if your cluster is OK:
```
oc -n linbit-sds exec deployment/linstor-controller -- linstor node list
+---------------------------------------------------------------------------+
| Node                     | NodeType  | Addresses                 | State  |
|===========================================================================|
| node01.tnf.rh.hpecic.net | SATELLITE | 10.129.0.231:3366 (PLAIN) | Online |
| node02.tnf.rh.hpecic.net | SATELLITE | 10.128.1.24:3366 (PLAIN)  | Online |
+---------------------------------------------------------------------------+
```

```
oc -n linbit-sds exec deployment/linstor-controller -- linstor storage-pool list
+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| StoragePool          | Node                     | Driver   | PoolName               | FreeCapacity | TotalCapacity | CanSnapshots | State | SharedName                                    |
|===========================================================================================================================================================================================|
| DfltDisklessStorPool | node01.tnf.rh.hpecic.net | DISKLESS |                        |              |               | False        | Ok    | node01.tnf.rh.hpecic.net;DfltDisklessStorPool |
| DfltDisklessStorPool | node02.tnf.rh.hpecic.net | DISKLESS |                        |              |               | False        | Ok    | node02.tnf.rh.hpecic.net;DfltDisklessStorPool |
+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
```

6. Create your Linstor Storage Pool


Where the device name is the same on all nodes
```
apiVersion: piraeus.io/v1
kind: LinstorSatelliteConfiguration
metadata:
  name: storage-satellites
spec:
  storagePools:
    - lvmThinPool:
        volumeGroup: vgdata01
      name: vgdata01-thin
      source:
        hostDevices:
          - /dev/sdb
```

If the device name is different on each node
```
apiVersion: piraeus.io/v1
kind: LinstorSatelliteConfiguration
metadata:
  name: storage-node01
spec:
  nodeSelector:
    kubernetes.io/hostname: node01.tnf.rh.hpecic.net
  storagePools:
    - name: vgdata01-thin
      lvmThinPool:
        volumeGroup: vgdata01
      source:
        hostDevices:
          - /dev/sdc
          - /dev/sdd
```

```
apiVersion: piraeus.io/v1
kind: LinstorSatelliteConfiguration
metadata:
  name: storage-node02
spec:
  nodeSelector:
    kubernetes.io/hostname: node02.tnf.rh.hpecic.net
  storagePools:
    - name: vgdata01-thin
      lvmThinPool:
        volumeGroup: vgdata01
      source:
        hostDevices:
          - /dev/sdl
          - /dev/sdm
```


Check if the Storage Pool is OK:

```
dmartini@dmartini-mac ~ % oc -n linbit-sds exec deployment/linstor-controller -- linstor storage-pool list
+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| StoragePool          | Node                     | Driver   | PoolName               | FreeCapacity | TotalCapacity | CanSnapshots | State | SharedName                                    |
|===========================================================================================================================================================================================|
| DfltDisklessStorPool | node01.tnf.rh.hpecic.net | DISKLESS |                        |              |               | False        | Ok    | node01.tnf.rh.hpecic.net;DfltDisklessStorPool |
| DfltDisklessStorPool | node02.tnf.rh.hpecic.net | DISKLESS |                        |              |               | False        | Ok    | node02.tnf.rh.hpecic.net;DfltDisklessStorPool |
| vgdata01-thin        | node01.tnf.rh.hpecic.net | LVM_THIN | vgdata01/vgdata01-thin |     5.43 TiB |      5.46 TiB | True         | Ok    | node01.tnf.rh.hpecic.net;vgdata01-thin        |
| vgdata01-thin        | node02.tnf.rh.hpecic.net | LVM_THIN | vgdata01/vgdata01-thin |     5.43 TiB |      5.46 TiB | True         | Ok    | node02.tnf.rh.hpecic.net;vgdata01-thin        |
+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
```

7. Create the Storage Class

```
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: linstor-production-fast
provisioner: linstor.csi.linbit.com
volumeBindingMode: WaitForFirstConsumer # Ou WaitForFirstConsumer
allowVolumeExpansion: true

parameters:
  # Configuration de base
  autoPlace: "2"
  storagePool: "vgdata01-thin"
  allowRemoteVolumeAccess: "true"

  # Optimisations DRBD contre la lenteur de réplication
  property.DrbdOptions/Disk/resync-rate: "800M"
  property.DrbdOptions/Net/max-buffers: "16384"
  property.DrbdOptions/Net/sndbuf-size: "2M"
  property.DrbdOptions/Net/rcvbuf-size: "2M"
```

## LinBit Monitoring

1. Install Grafana Operator

![grafana-operator](images/grafana-operator.png)

2. Enable OpenShift Monitoring UserWorkload

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: cluster-monitoring-config
  namespace: openshift-monitoring
data:
  config.yaml: |
    enableUserWorkload: true
```

3. Deploy LINSTOR Pod monitor

```
oc -k "https://github.com/linbit/linstor-operator-builder//config/monitoring?ref=v2"
```

4. Add role

```
oc adm policy add-role-to-user openshift-monitoring/monitoring-rules-view -z prometheus-k8s -n linbit-sds

oc create sa grafana-monitoring-sa -n linbit-sds

oc adm policy add-cluster-role-to-user cluster-monitoring-view -z grafana-monitoring-sa -n linbit-sds

oc create token grafana-monitoring-sa -n linbit-sds
```

5. Deploy Grafana instance

```
apiVersion: grafana.integreatly.org/v1beta1
kind: Grafana
metadata:
  labels:
    dashboards: linstor
  name: linstor-grafana
  namespace: linbit-sds
spec:
  config:
    log:
      mode: console
  ingress: {}
```

6. Create Grafana route

```
kind: Route
apiVersion: route.openshift.io/v1
metadata:
  name: grafana
  namespace: linbit-sds
spec:
  host: grafana-linbit-sds.apps.tnf.rh.hpecic.net
  to:
    kind: Service
    name: linstor-grafana-service
    weight: 100
  port:
    targetPort: grafana
  tls:
    termination: edge
  wildcardPolicy: None
```

7. Deploy Grafana DataSource

```
apiVersion: grafana.integreatly.org/v1beta1
kind: GrafanaDatasource
metadata:
  name: openshift-prometheus
  namespace: linbit-sds
spec:
  allowCrossNamespaceImport: false
  datasource:
    access: proxy
    jsonData:
      httpHeaderName1: Authorization
      tlsSkipVerify: true
    name: Prometheus
    secureJsonData:
      httpHeaderValue1: "Bearer <TOKEN>"
    type: prometheus
    url: 'https://thanos-querier.openshift-monitoring.svc.cluster.local:9091'
  instanceSelector:
    matchLabels:
      dashboards: linstor
```

8. Import LinBit Dashboard

https://raw.githubusercontent.com/LINBIT/linstor-operator-builder/v2/charts/linbit-sds/dashboard.json

9. Result

![grafana-dashboard](images/grafana-dashboard.png)

## LinBit dedicated Network

1. For node01.tnf.rh.hpecic.net

```
apiVersion: piraeus.io/v1
kind: LinstorSatelliteConfiguration
metadata:
  name: storage-network-node01
spec:
  nodeSelector:
    kubernetes.io/hostname: node01.tnf.rh.hpecic.net
  podTemplate:
    spec:
      containers:
        - env:
            - name: LS_SATELLITE_IP
              value: 192.168.100.1
          name: linstor-satellite
      dnsPolicy: ClusterFirstWithHostNet
      hostNetwork: true
```

2. For node02.tnf.rh.hpecic.net

```
apiVersion: piraeus.io/v1
kind: LinstorSatelliteConfiguration
metadata:
  name: storage-network-node02
spec:
  nodeSelector:
    kubernetes.io/hostname: node02.tnf.rh.hpecic.net
  podTemplate:
    spec:
      containers:
        - env:
            - name: LS_SATELLITE_IP
              value: 192.168.100.2
          name: linstor-satellite
      dnsPolicy: ClusterFirstWithHostNet
      hostNetwork: true
```

3. Result

```
oc -n linbit-sds exec deployment/linstor-controller -- linstor node list 
+---------------------------------------------------------------------------+
| Node                     | NodeType  | Addresses                 | State  |
|===========================================================================|
| node01.tnf.rh.hpecic.net | SATELLITE | 10.6.187.172:3366 (PLAIN) | Online |
| node02.tnf.rh.hpecic.net | SATELLITE | 10.6.187.173:3366 (PLAIN) | Online |
+---------------------------------------------------------------------------+
```