Links and descriptions for Kubernetes images to be used with `xcluster`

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

# K8s images

Images for the "internal" K8s. It is built from scratch and lacks some features such as security. It is however very useful for developing functions in the networking area, for instance there is ipv6 support.

### Basic image

* http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s.img.xz

This is a snap-shot build from the K8s "master" branch. It will be updated in unspecified intervals. This image (a similar one that is) was included in the `xcluster` releases <v2.0.

### 1.14.1

* http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-1.14.1.img.xz

Kubernetes 1.14.1

### K8s with the dual-stack PR #73977 applied

* http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-pr73977.img.xz


# K3s images

### Basic image

* http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k3s.img.xz

The "standard" setup with ipv4 and flannel CNI-plugin. The `k3s-private-reg` ovl can be used for a local private docker registry.

### Calico image

* http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k3s-calico.img.xz

K3s with the [calico](http://www.projectcalico.org/) CNI-plugin. All images needed for startup are pre-loaded using the k3s [Air-gap support](https://github.com/rancher/k3s#air-gap-support)
