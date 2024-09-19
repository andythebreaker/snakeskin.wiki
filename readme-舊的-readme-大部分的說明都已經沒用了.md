# snakeskin

# todo next

![image](https://github.com/user-attachments/assets/8ec9e90b-57b7-494a-90dc-9516f39ef80c)

![image](https://github.com/user-attachments/assets/72405887-4e6a-4c94-bc62-528f22270c71)


![image](https://github.com/user-attachments/assets/4b3ae72b-953a-4b1c-87e8-b5549eab8691)

## 在第2.3張圖中使用第一張圖的資料


# 重大公告，這個不修了 因為 out of spec

to do 接下來 修 這個

![image](https://github.com/user-attachments/assets/043fb5c0-fec1-4739-b414-ef01138af2f1)


![image](https://github.com/user-attachments/assets/e4148f70-733b-44cb-9233-51c7cea19fde)


除了這個之外
![image](https://github.com/user-attachments/assets/6973bbd8-eba7-430d-8045-5b8e0d6a3284)

可以用索引值

---


```function findAndFilterSVGNodes() {
    // Find all <g> elements with class 'sankey-node'
    const nodes = document.querySelectorAll('g.sankey-node');

    // Filter out nodes that include "林于馨" in their innerHTML
    const filteredNodes = Array.from(nodes).filter(node => node.innerHTML.includes("林于馨"));

    // Array to store object representations of <rect> elements
    let rects = [];

    // Iterate over filtered nodes and find <rect> elements inside
    filteredNodes.forEach(node => {
        const rectElements = node.querySelectorAll('rect');
        rectElements.forEach(rect => {
            // Get width and height of <rect>
            const width = rect.getAttribute('width');
            const height = rect.getAttribute('height');
            // Get x and y position of <rect> relative to the SVG or parent container
            const x = rect.getAttribute('x');
            const y = rect.getAttribute('y');
            
            // Store information in an object
            rects.push({ width, height, x, y });
        });
    });

    // Return array of objects containing width, height, x, y of <rect> elements
    return rects;
}
```
---

## 分析`https://github.com/plotly/plotly.js`

### 範例程式`https://plotly.com/javascript/sankey-diagram/#basic-sankey-diagram`

- 加上DIV在BODY中
- 該DIV ID是`'myDiv'`

```javascript=
Plotly.react('myDiv', data, layout)
```

#### 追蹤

- `Plotly.react('myDiv', data, layout)`
- `plotDone = exports.newPlot(gd, data, layout, config);`
  - 與plotly.js hello word相同 (大概是這樣)
  ```
  import "https://unpkg.com/virtual-webgl@1.0.6/src/virtual-webgl.js"
  import "./plotly-2.33.0.js"
  import "https://cdn.jsdelivr.net/npm/mathjax@3.2.2/es5/tex-svg.js"
  Plotly.newPlot("gd", [{ y: [1, 2, 3] }])
  ```
- `return exports._doPlot(gd, data, layout, config);`

---
