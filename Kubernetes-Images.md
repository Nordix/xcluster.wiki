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

The images contains kernel modules for a specific kernel version and this must match the version of the kernel used in `xcluster`. This creates a (most unfortunate) relation between the images and the `xcluster` release. The "Default image" can only be used on the latest `xcluster` release. For other images the xcluster release version is specified.


# K8s images

Images for the "internal" K8s. It is built from scratch and lacks some features such as security. It is however very useful for developing functions in the networking area, for instance there is ipv6 support.

### Default image

* Xcluster version `v2.1`; http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s.img.xz

This is a snap-shot build from the K8s "master" branch possibly with assorted PRs applied. It will be updated in unspecified intervals. This image (a similar one that is) was included in the `xcluster` releases <v2.0.

At the moment this image includes k8s dual-stack PRs; [#79386](https://github.com/kubernetes/kubernetes/pull/79386) and [#80627](https://github.com/kubernetes/kubernetes/pull/80627). The k8s version is weird;
```
# kubectl version
Client Version: version.Info{Major:"", Minor:"", GitVersion:"v0.0.0-master+$Format:%h$", GitCommit:"077e444c8c32014d62ef380e63336940c4036684", GitTreeState:"clean", BuildDate:"2019-08-06T08:06:16Z", GoVersion:"go1.12.5", Compiler:"gc", Platform:"linux/amd64"}
```
but you can test dual-stack as described in ovl [k8s-dual-stack](https://github.com/Nordix/xcluster/blob/master/ovl/k8s-dual-stack/README.md)


### 1.14.1

* Xcluster release `v2.0`; http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-1.14.1.img.xz

### 1.15.2

* Xcluster release `v2.1`; http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-1.15.2.img.xz

# K3s images

### Basic image

* Xcluster release `v2.0`; http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k3s.img.xz

The "standard" setup with ipv4 and flannel CNI-plugin. The `k3s-private-reg` ovl can be used for a local private docker registry.

### Calico image

* Xcluster release `v2.0`; http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k3s-calico.img.xz

K3s with the [calico](http://www.projectcalico.org/) CNI-plugin. All images needed for startup are pre-loaded using the k3s [Air-gap support](https://github.com/rancher/k3s#air-gap-support)
