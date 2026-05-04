# Short Response: Intro to React, Components, and useState

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1 — Components and JSX

What is a React component, and what is JSX? Explain how JSX differs from plain HTML. Use a brief code example to support your answer.

**Your answer:**

A React component is basically a reusable piece of the UI, like a building block for your app. JSX is the syntax React uses that looks like HTML, but it’s actually JavaScript under the hood.

The difference is that JSX lets you mix JavaScript into your layout, like putting variables or logic inside curly braces. It also has small differences like using className instead of class.
For example, you could have a component that shows a greeting and inserts someone’s name dynamically instead of hardcoding it.

---

## Question 2 — The Build Step and Vite

A browser cannot run a `.jsx` file directly. Why not? Explain the role of a build step and what it means to "compile" code in simple terms.

**Your answer:**

A browser cant run `.jsx` files because JSX isnt real Javascript, its more like a shortcut that needs to be translated first. The build step is what converts that JSX into regular JavaScript that the browser understands. When people say “compile,” they just mean turning your code into a version that can actually run.
So basically, tools like Vite take your React code and transform it behind the scenes so the browser can read it properly.

---

## Question 3 — useState

What does `useState` return, and what are the two things you get back from it? Describe how to use those values to render data and to update that data.

**Your answer:**

useState gives you two things: the current value of your state and a function to update it. You use the value to show something on the screen, and the function to change it when something happens, like a button click. When you update the state, React automatically re-renders the component so the UI updates.

For example, you might have a number that increases every time a button is clicked—the value shows the number, and the function updates it.

---

## Question 4 — Lifting State Up

What does it mean to "lift state up," and when is it necessary? Use a concrete example.

**Your answer:**

Lifting state up means moving state to a parent component so multiple components can share it. You do this when different parts of your app need the same data and need to stay in sync. Instead of each component having its own version, the parent controls it and passes it down.
For example, if one part of your app is typing something and another part is displaying it, they both need access to the same value, so the state lives in the parent.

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

The problem is that the code is directly changing the original array instead of making a new one. React doesn’t like when you mutate state like that because it won’t always detect the change. Even though the data technically changes, React might not re-render the UI.

The fix is to create a new array when adding the new item instead of modifying the old one. That way React sees it as a new value and updates the screen.
For example, instead of adding something to the same list, you make a brand new list that includes the old items plus the new one.

---
