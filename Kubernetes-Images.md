Links and descriptions for Kubernetes images to be used with `xcluster`

# NOTE

* K8s images <v1.16.2 suffers from a CoreDNS problem; queries from a POD on the same node as the `coredns` pod fails.
* When the `metrics-server` is included helm will fail if the metrics-server is not yet ready. Check/wait with;
```
kubectl get apiservice v1beta1.metrics.k8s.io -o json | jq -r .status.conditions[].status 2>&1 | grep -q True
kubectl wait -A --timeout=150s --for condition=Ready --all pods
```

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

The images contains kernel modules for a specific kernel version and this must match the version of the kernel used in `xcluster`. This creates a (most unfortunate) relation between the images and the `xcluster` release. The "Default image" can only be used on the latest `xcluster` release. For other images the xcluster release version is specified. There may also be a link to a `bzImage` that matches the image.


# K8s images

Images for the "internal" K8s. It is built from scratch and lacks some features such as security. It is however very useful for developing functions in the networking area, for instance there is dual-stack support.

### Default image

* Xcluster version `v2.3-`; http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s.img.xz

This may be a snap-shot build from the K8s "master" branch possibly with assorted PRs applied. It will be updated in unspecified intervals. This image (a similar one that is) was included in the `xcluster` releases <v2.0.

Versions: K8s v1.17.0, kernel linux-5.3

This image includes the "metric-server" which make `kubectl top` work but please see the note about `helm` above.

### v1.18.0-beta.1

* Xcluster release `v3.x`;http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-v1.18.0-beta.1.img.xz

This image *requires* an `xcluster` version >=v3.0.0. This because K8s v1.18 must have "hugetlb" enabled in the kernel and that is not enabled in xcluster < v3.0.0.

### v1.17.2

* Xcluster release `v2.5-`; http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-v1.17.2.img.xz

### 1.16.2

* Xcluster release `v2.3` ([bzImage-5.3.0](http://artifactory.nordix.org/artifactory/cloud-native/xcluster/kernels/bzImage-5.3.0)); http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-1.16.2.img.xz

### 1.16.0

* Xcluster release `v2.3`; http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-1.16.0.img.xz

### 1.14.1

* Xcluster release `v2.0`; http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-1.14.1.img.xz

### 1.15.2

* Xcluster release `v2.1-v2.2`; http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-1.15.2.img.xz

# k8s-xcluster images

[K8s-xcluster](https://github.com/Nordix/xcluster/tree/master/ovl/k8s-xcluster) provides a way of using `xcluster` with different CNI-plugins.

* Xcluster release `v2.3`; http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-xcluster.img.xz

# K3s images

### Basic image

* Xcluster release `v2.0`; http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k3s.img.xz

The "standard" setup with ipv4 and flannel CNI-plugin. The `k3s-private-reg` ovl can be used for a local private docker registry.

### Calico image

* Xcluster release `v2.0`; http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k3s-calico.img.xz

K3s with the [calico](http://www.projectcalico.org/) CNI-plugin. All images needed for startup are pre-loaded using the k3s [Air-gap support](https://github.com/rancher/k3s#air-gap-support)
