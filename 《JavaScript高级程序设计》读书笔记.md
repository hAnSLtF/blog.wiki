# 第9章 客户端检测

- 最常用的客户端检测形式是**能力检测**，能力检测的目标不是识别浏览器，而是识别浏览器是否具有某种能力。
```javascript
if (object.propertyInQuestion) {
    // use object.propertyInQuestion
}
```