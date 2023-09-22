Links and descriptions for Kubernetes images to be used with `xcluster`


# Usage

Download and uncompress an image. Example;
```
curl -L http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-v1.28.2.img | xz -d > /tmp/hd-k8s-v1.28.2.img
```
Then set the `__image` variable to point to the image and start. Example:
```
export __image=/tmp/hd-k8s-v1.28.2.img
xc mkcdrom; xc start
```

# Kubernetes images

* hd-k8s-(ver).img.xz

This includes xcluster-internal CNI plugin (k8s-cni-bridge) and works out of the box. The default CNI plugin is suppressed if another CNI plugin is included. Example:
```
export __image=/tmp/hd-k8s-v1.28.2.img
xc mkcdrom k8s-cni-calico; xc start
```


### Deprecated hd-k8s-xcluster

hd-k8s-xcluster-*.img is obsolete and removed

## Images for supported K8s versions

* [hd-k8s-v1.28.2.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-v1.28.2.img.xz)
