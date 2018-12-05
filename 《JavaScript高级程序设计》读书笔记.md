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

DOM（文档对象模型）是针对 HTML 和 XML 文档的一个 API，将文档解析成一个由节点和对象（包含属性和方法）组成的结构集合，它会将 web 页面和脚本或程序语言连接起来。 

例，`getElementsByTagName` 方法可返回所有 `p` 元素列表：
```javascript
paragraphs = document.getElementsByTagName("P");
// paragraphs[0] is the first <p> element
// paragraphs[1] is the second <p> element, etc.
alert(paragraphs[0].nodeName);
```

- DOM 定义了一个 Node 接口，该接口将由 DOM 中的所有节点类型实现，其自身则是由 Node 类型实现，总共有 12 种节点类型，所有的节点类型都继承自 Node 类型。

  - `Node.ELEMENT_NODE(1)`
  - `Node.ATTRIBUTE_NODE(2)`
  - `Node.TEXT_NODE(3)`
  - `Node.CDATA_SECTION_NODE(4)`
  - `Node.ENTITY_REFERENCE_NODE(5)`
  - `Node.ENTITY_NODE(6)`
  - `Node.PROCESSING_INSTRUCTION_NODE(7)`
  - `Node.COMMENT_NODE(8)`
  - `Node.DOCUMENT_NODE(9)`
  - `Node.DOCUMENT_TYPE_NODE(10)`
  - `Node.DOCUMENT_FRAGMENT_NODE(11)`
  - `Node.NOTATION_NODE(12)`

  可以通过节点的 `nodeType` 方法来确定节点的类型。

- 在众多的节点类型中，`Element 类型`是最常用的类型，它表示了文档中的所有元素，提供了对元素标签名、子节点及特性的访问。特性即是 HTML 元素中的标准特性，如 id、title、classNname等，可以通过`getAttribute()`、`setAttribute()`和 `removeAttribute()`来操作特性。

- 文档中所有节点的关系都以树形的结构所呈现，归结到一层层的父子关系，以及同层的兄弟关系。每个节点都有一个`childNodes`属性，其中保存着`NodeList`对象，`NodeList`对象是一个类数组对象，保存着该节点子节点的位置信息。可通过 `childNodes`、`parentNode`、`nextSibling`、`previousSibling` 等方法去访问这些关系节点。

- DOM 提供了一些列操作节点的方法，例如 `appendChild()`、`insertBefore()`、`replaceChild()`、`cloneNode()`等等。

- `NodeList`对象是动态的，每当文档的结构发生更新，他们都会更新，对 DOM 文档进行实时的轮询，其开销巨大，所以我们应当尽量减少 DOM 操作，这也是现代流行框架（ReactJS、Vue、Angular等）速度快的原因之一（他们不会频繁操作 DOM）。

- Virtual DOM（虚拟 DOM）

  1. 用 JS 对象结构表示 DOM 树的结构；然后用这个树构建一个真正的 DOM 树，插到文档当中。
  2. 当状态变更的时候，重新构造一棵新的对象树。然后用新的树和旧的树进行比较，记录两棵树差异。
  3. 把步骤 2 所记录的差异应用到步骤 1 所构建的真正的DOM树上，视图就更新了。

  Virtual DOM 本质上就是在 JS 和 DOM 之间做了一个缓存。
