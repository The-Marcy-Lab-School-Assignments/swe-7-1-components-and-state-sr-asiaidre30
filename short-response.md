# Short Response: Intro to React, Components, and useState

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1 — Components and JSX

What is a React component, and what is JSX? Explain how JSX differs from plain HTML. Use a brief code example to support your answer.

**Your answer:**

A React component is a reusable piece of a user interface that can contain its own structure and behavior. JSX is a syntax that allows us to write HTML-like elements inside JavaScript when building React components. Unlike plain HTML, JSX can include JavaScript expressions inside curly braces and uses some different attributes, such as `className` instead of `class`. For example, a React component can use a JavaScript variable inside JSX to display a name dynamically.

```jsx
const Greeting = () => {
  const name = "Asia";

  return <h1>Hello, {name}!</h1>;
};
---

## Question 2 — The Build Step and Vite

A browser cannot run a `.jsx` file directly. Why not? Explain the role of a build step and what it means to "compile" code in simple terms.

**Your answer:**

A browser cannot run a .jsx file directly because JSX is not standard JavaScript that the browser can understand by itself. The build step transforms JSX and other source code into JavaScript that the browser can run. When we say code is being compiled, we mean that the source code is being transformed into a format that can be executed by the browser. Tools like Vite perform this process during development and can create browser-ready files in a build output such as the dist directory.



---

## Question 3 — useState

What does `useState` return, and what are the two things you get back from it? Describe how to use those values to render data and to update that data.

**Your answer:**

useState returns an array containing two values: the current state value and a setter function that updates that state. We can use the state value to render data in the component's JSX. We use the setter function when we want to update the state, such as when a user clicks a button. When the setter function updates the state, React re-renders the component so the updated value appears on the screen.

For example:
const [count, setCount] = useState(0);
Here, count is the current value and setCount is the function used to update it.

---

## Question 4 — Lifting State Up

What does it mean to "lift state up," and when is it necessary? Use a concrete example.

**Your answer:**

Lifting state up means moving state from a child component into their closest common parent so multiple components can use the same data. This is necessary when two sibling components need to access or update the same piece of information. For example, a parent component could store a user's search text and pass the value to one child that displays it while passing a handler function to another child that updates it. This keeps both components synchronized because the shared state is controlled by the parent.

---

## Question 5 — Bug Fix

The component below has a bug. When the user clicks "Add Cherries," the list never updates on screen. Identify what is wrong, write the corrected code, and explain **why** the original code fails in React.

```jsx
const ShoppingList = () => {
  const [items, setItems] = useState(["apples", "bananas"]);

  const addItem = () => {
    items.push("cherries");
    setItems(items);
  };

  return (
    <>
      <ul>
        {items.map((item, i) => (
          <li key={i}>{item}</li>
        ))}
      </ul>
      <button onClick={addItem}>Add Cherries</button>
    </>
  );
};
```

**Your answer:**

The problem is that items.push("cherries") directly mutates the existing state array. After that, setItems(items) passes the same array reference back to React instead of creating a new array. React uses reference equality to help determine whether state has changed, so passing the same array reference can prevent the component from re-rendering. The solution is to create a new array with the existing items and "cherries" and pass that new array to the setter.
The corrected code is:
const ShoppingList = () => {
 const [items, setItems] = useState(["apples", "bananas"]);

 const addItem = () => {
   setItems([...items, "cherries"]);
 };

 return (
   <>
     <ul>
       {items.map((item, i) => (
         <li key={i}>{item}</li>
       ))}
     </ul>

     <button onClick={addItem}>Add Cherries</button>
   </>
 );
};
The corrected code creates a new array using the spread operator. Because the new array has a different reference from the old state, React can detect the state change and re-render the component with "cherries" added.

---
