# 1. Class Component – Sequence Diagram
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
# 2. Functional Component (Hooks) – Sequence Diagram
## 📌 Flow

```
User Action / App Start
        ↓
Function executes
        ↓
useState initialized
        ↓
return JSX (render)
        ↓
useEffect() runs (after render)
        ↓
(UI shown)

--- When state changes ---

setState()
        ↓
Function re-executes
        ↓
New JSX returned
        ↓
useEffect() runs again (if dependency changes)

```
