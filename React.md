# Class Component – Sequence Diagram
## 📌 Flow (Mount + Update)

```
User Action / App Start
        ↓
constructor()
        ↓
render()
        ↓
componentDidMount()
        ↓
(UI shown)

--- When state/props change ---

setState()
        ↓
shouldComponentUpdate()
        ↓
render()
        ↓
componentDidUpdate()
```
