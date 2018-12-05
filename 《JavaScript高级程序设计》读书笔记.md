# 第9章 客户端检测

由于各大浏览器之前存在的差异，开发人员需要利用客户端检测方法，且尽量使用更加通用的方法，来突破或者规避种种局限性。

- 最常用的客户端检测形式是**能力检测**，能力检测的目标不是识别浏览器，而是识别浏览器是否具有某种能力。

```javascript
function isHostMethod(object, property) {
    var t = typeof object[property];
    return t == 'function' || (!!(t == 'object' && object[property])) || t == 'unknown';
}
```

- `navigator.userAgent` 保存着客户端的相关信息。

# 第10章 DOM

DOM（文档对象模型）是针对 HTML 和 XML 文档的一个 API，用层次化的节点树的形式，让开发人员控制、修改页面。

