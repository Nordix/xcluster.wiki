Links and descriptions for Kubernetes images to be used with `xcluster`

# NOTE

* K8s images > v1.19 *requires* an `xcluster` version >=v5.4.0. Because the unsecure API access (http) is finally obsolete in v1.20.0. Https and a secret token ("kallekula") must be used.

* K8s images >= v1.19 *requires* an `xcluster` version >=v5.0.0. This because K8s v1.19 must have "seccomp" enabled in the kernel. Older images will **not** work with >=v5.0.0 unless a kernel without seccomp is specified.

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

### Snap-shot images

A snap-shot build from the K8s "master" branch possibly with assorted PRs applied. Will be updated in unspecified intervals and will probably only work with the latest `xcluster` version.

* [hd-k8s.img.xz](http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s.img.xz)
* [hd-k8s-xcluster.img.xz](http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-xcluster.img.xz)

Current version `v1.20.0-beta.1.663+147a120948482e`. **Requires xcluster >= v5.4.0** for the sercure API access.

For a more main-stream image choose an image for supported K8s versions below.

## Alpha/beta/rc images for the next K8s version

Includes dual-stack phase.3. **Requires xcluster >= v5.4.0** for the sercure API access.

* [hd-k8s-v1.20.0-beta.1.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-v1.20.0-beta.0.img.xz)
* [hd-k8s-xcluster-v1.20.0-beta.1.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-xcluster-v1.20.0-beta.0.img.xz)

## Images for supported K8s versions

Use `xcluster` >= v5.0.0 since the kernel must have "seccomp".

#### Latest

* [hd-k8s-v1.19.4.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-v1.19.4.img.xz)
* [hd-k8s-xcluster-v1.19.4.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-xcluster-v1.19.4.img.xz)
* [hd-k8s-v1.18.12.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-v1.18.12.img.xz)
* [hd-k8s-xcluster-v1.18.12.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-xcluster-v1.18.12.img.xz)

#### Older

* [hd-k8s-v1.19.3.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-v1.19.3.img.xz)
* [hd-k8s-xcluster-v1.19.3.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-xcluster-v1.19.3.img.xz)
* [hd-k8s-v1.18.9.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-v1.18.9.img.xz)
* [hd-k8s-xcluster-v1.18.9.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-xcluster-v1.18.9.img.xz)
* [hd-k8s-v1.17.12.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-v1.17.12.img.xz)
* [hd-k8s-xcluster-v1.17.12.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-xcluster-v1.17.12.img.xz)
* [hd-k8s-v1.19.2.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-v1.19.2.img.xz)
* [hd-k8s-xcluster-v1.19.2.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-xcluster-v1.19.2.img.xz)
* [hd-k8s-v1.19.1.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-v1.19.1.img.xz)
* [hd-k8s-xcluster-v1.19.1.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-xcluster-v1.19.1.img.xz)
* [hd-k8s-v1.19.0.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-v1.19.0.img.xz)
* [hd-k8s-xcluster-v1.19.0.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-xcluster-v1.19.0.img.xz)
* [hd-k8s-v1.18.8.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-v1.18.8.img.xz)
* [hd-k8s-xcluster-v1.18.8.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-xcluster-v1.18.8.img.xz)

## Images for supported K8s versions without seccomp

For `xcluster` >= v5.0.0 you must use a kernel without seccomp when using these images;
```
export __kver=linux-5.7.6
```

Images <v1.17.0 are single-stack ipv4 newer are dual-stack.

* [hd-k8s-v1.18.5.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-v1.18.5.img.xz)
* [hd-k8s-xcluster-v1.18.5.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-xcluster-v1.18.5.img.xz)
* [hd-k8s-v1.17.7.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-v1.17.7.img.xz)
* [hd-k8s-xcluster-v1.17.7.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-xcluster-v1.17.7.img.xz)


#### Older builds

* [hd-k8s-v1.18.4.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-v1.18.4.img.xz)
* [hd-k8s-xcluster-v1.18.4.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-xcluster-v1.18.4.img.xz)
* [hd-k8s-v1.17.6.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-v1.17.6.img.xz)
* [hd-k8s-xcluster-v1.17.6.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-xcluster-v1.17.6.img.xz)

## Older K8s versions

* [hd-k8s-v1.16.11.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-v1.16.11.img.xz)
* [hd-k8s-xcluster-v1.16.11.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-xcluster-v1.16.11.img.xz)
* [hd-k8s-v1.16.10.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-v1.16.10.img.xz)
* [hd-k8s-xcluster-v1.16.10.img.xz](https://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-xcluster-v1.16.10.img.xz)
* [hd-k8s-v1.10.13.img.xz](http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-v1.10.13.img.xz)
* [hd-k8s-v1.12.10.img.xz](http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-v1.12.10.img.xz)
* [hd-k8s-1.14.1.img.xz](http://artifactory.nordix.org/artifactory/cloud-native/xcluster/images/hd-k8s-1.14.1.img.xz) (queries from a POD on the same node as the `coredns` pod fails)
