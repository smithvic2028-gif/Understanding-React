# Understanding React

## What is React?

React is a JavaScript library (combined with HTML/JSX) that lets you build user interfaces where data changes are efficiently reflected in the UI. It uses a structure sometimes called the **virtual DOM** (an in-memory representation of the UI, like a tree) to figure out the minimal set of changes needed and update the real DOM efficiently.

- **DOM (Document Object Model):** the browser's tree-like representation of an HTML page, which JavaScript can read and manipulate.
- **Virtual DOM:** React's lightweight copy of the DOM tree. React compares (diffs) the virtual DOM against the previous version to determine the smallest set of real DOM updates needed.

## Library vs. Framework

| Library | Framework |
|---|---|
| A tool that provides specific functionality | A set of tools and guidelines for building apps |
| You call it when you need it (e.g., React helps with the UI) | It calls your code and dictates structure |
| Example: Bootstrap (CSS library) — install with `npm i bootstrap@5.2.3` | Example: Angular, Next.js |

## Props vs. State

| Props | State |
|---|---|
| Input passed to a component, similar to function arguments | Data managed internally by a component, similar to local variables |
| Read-only from the component's perspective | Can be updated, and updating it triggers a re-render |

## Importing Components

```tsx
import ListGroup from "./components/ListGroup";
// imports ./components/ListGroup.tsx (relative to current file) into App.tsx

import Message from "./Message";
// imports ./Message.tsx (relative to current file) into App.tsx
```

## Example: App Component

```tsx
function App() {
  let items = ["New York", "San Francisco", "Tokyo", "London", "Paris"];

  let handleSelectItem = (item: string) => {
    console.log(item);
  };

  return (
    <div>
      <ListGroup
        items={items}
        heading="Cities"
        onSelecItem={handleSelectItem}
      />
    </div>
  );
}

export default App;
```

## Example: ListGroup Component

Notes on concepts used below:

- **Fragments (`<>...</>`)**: used so a component doesn't add an extra wrapping element to the DOM tree. Equivalent to importing and using `Fragment` from `"react"`.
- **JSX vs HTML**: when translating HTML to JSX, use `className` instead of `class`. Attributes like `aria-current="true"` are kept for accessibility.
- **`useState` hook**: allows a functional component to hold and update state.
  - `arr[0]` → the current state value
  - `arr[1]` → the function used to update the state value
- **Conditional rendering**: e.g. `items.length === 0 && <p>No item found</p>` renders the paragraph only when there are no items (equivalent to a ternary: `items.length === 0 ? <p>No item found</p> : null`).

```tsx
import { MouseEvent, useState } from "react";

interface ListGroupProps {
  items: string[];
  heading: string;
  onSelecItem: (item: string) => void; // function that takes a string and returns void
}

function ListGroup({ items, heading, onSelecItem }: ListGroupProps) {
  // Hook for using state in a functional component;
  // stores the selected index and updates it when an item is clicked
  const [selectedIndex, setSelectedIndex] = useState(-1);

  const massages = items.length === 0 && <p>No item found</p>;

  return (
    <>
      <h1>{heading}</h1>
      {massages}
      <ul className="list-group">
        {items.map((item, index) => (
          <li
            className={
              selectedIndex === index
                ? "list-group-item active"
                : "list-group-item"
            }
            key={item}
            onClick={() => {
              setSelectedIndex(index);
              onSelecItem(item);
            }} // sets selectedIndex to the clicked item's index
          >
            {item}
          </li>
        ))}
      </ul>
    </>
  );
}

export default ListGroup;
```
