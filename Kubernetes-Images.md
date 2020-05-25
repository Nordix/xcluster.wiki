Links and descriptions for Kubernetes images to be used with `xcluster`

# NOTE

* From `xcluster v4.x` K8s dual-stack is default.

* When the `metrics-server` is included helm will fail if the metrics-server is not yet ready. Check/wait with;
```
kubectl get apiservice v1beta1.metrics.k8s.io -o json | jq -r .status.conditions[].status 2>&1 | grep -q True
kubectl wait -A --timeout=150s --for condition=Ready --all pods
```

* K8s images >=1.18 *requires* an `xcluster` version >=v3.0.0. This because K8s v1.18 must have "hugetlb" enabled in the kernel.

# Usage

Download and uncompress an image. Example;
```
curl -L http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s.img.xz | xz -d > /tmp/hd-k8s.img
```
Then set the `__image` variable to point to the image and start. Example;
```
export __image=/tmp/hd-k8s.img
xc mkcdrom; xc start
```

# Kubernetes images

There a two variations;

* hd-k8s-(ver).img.xz
* hd-k8s-xcluster-(ver).img.xz

The first include the xcluster-internal CNI-plugin. It works out-of-the-box but you can't specify another CNI-plugin.

The second used [ovl/k8s-xcluster](https://github.com/Nordix/xcluster/tree/master/ovl/k8s-xcluster) where the "master" is not a part of the cluster. Here the CNI-plugin is not included and must be specified.

### Default image

This may be a snap-shot build from the K8s "master" branch possibly with assorted PRs applied. It will be updated in unspecified intervals.

* http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s.img.xz

Version; `v1.19.0-alpha.0.721+f8ff8f44206ff4`

### Versioned images

Images <v1.17.0 are single-stack ipv4 newer are dual-stack.

* https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-v1.18.3.img.xz
* https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-xcluster-v1.18.3.img.xz
* http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-v1.18.0.img.xz
* http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-v1.17.3.img.xz
* https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-v1.16.10.img.xz
* https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-xcluster-v1.16.10.img.xz

## Older images

**NOTE**; K8s images <v1.16.2 suffers from a CoreDNS problem; queries from a POD on the same node as the `coredns` pod fails.

* http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-v1.17.2.img.xz (single-stack ipv4)
* Xcluster release `v2.3`; http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-1.16.2.img.xz
* Xcluster release `v2.3`; http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-1.16.0.img.xz
* Xcluster release `v2.1-v2.2`; http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-1.15.2.img.xz
* Xcluster release `v2.0`; http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-1.14.1.img.xz
