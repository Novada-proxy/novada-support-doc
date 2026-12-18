# Table of contents

## 开始

* [概览](README.md)
* [快速开始](kai-shi/kuai-su-kai-shi.md)
* [认证](kai-shi/ren-zheng.md)
* [SDKs](kai-shi/sdks.md)

## 代理API

* ```yaml
  type: builtin:openapi
  props:
    models: false
    downloadLink: false
    grouping: by-tag
  dependencies:
    spec:
      ref:
        kind: openapi
        spec: 202607081754-proxy-cn-1
  ```

## 数据采集API

* ```yaml
  type: builtin:openapi
  props:
    models: false
    downloadLink: false
    grouping: by-tag
  dependencies:
    spec:
      ref:
        kind: openapi
        spec: capture-common-cn-20260713-1
  ```
* [Scraper API](shu-ju-cai-ji-api/scraper-api.md)
* ```yaml
  type: builtin:openapi
  props:
    models: false
    downloadLink: false
  dependencies:
    spec:
      ref:
        kind: openapi
        spec: 2663-capture-2-cn-1
  ```

## 资源管理

* ```yaml
  type: builtin:openapi
  props:
    models: false
    downloadLink: false
  dependencies:
    spec:
      ref:
        kind: openapi
        spec: 2663-cn-resource-1
  ```

## 参考资料

* [错误码](can-kao-zi-liao/cuo-wu-ma.md)
