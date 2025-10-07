## Shopping Cart App Using React

Shopping Cart App
Problem:

Create a Shopping Cart app where users can:

Add items to cart

Remove items

View total cost

Apply discounts

Use:

useReducer → to manage cart items and their quantities (ADD_ITEM, REMOVE_ITEM, CLEAR_CART)

useMemo → to compute total cart price and discounts efficiently (only when items change)

useCallback → to memoize addToCart and removeFromCart functions passed to child components (like <Product />)

useRef → to keep track of how many times the “Checkout” button was clicked (without triggering re-renders)

Hints:

useReducer stores all cart logic centrally

useMemo returns totalPrice

useRef holds checkoutCount

useCallback stabilizes cart operation functions

Code for Shopping Cart 

Shopping cart.jsx 

```
// shoppingcart.jsx
import React, { useReducer, useMemo, useCallback, useRef } from "react";

// Initial state of cart
const initialState = [];

// Reducer function to manage cart
function cartReducer(state, action) {
  switch (action.type) {
    case "ADD_ITEM":
      const existingItem = state.find(item => item.id === action.payload.id);
      if (existingItem) {
        return state.map(item =>
          item.id === action.payload.id
            ? { ...item, quantity: item.quantity + 1 }
            : item
        );
      }
      return [...state, { ...action.payload, quantity: 1 }];

    case "REMOVE_ITEM":
      return state
        .map(item =>
          item.id === action.payload.id
            ? { ...item, quantity: item.quantity - 1 }
            : item
        )
        .filter(item => item.quantity > 0);

    case "CLEAR_CART":
      return [];

    default:
      return state;
  }
}

// Product Component
function Product({ product, addToCart }) {
  return (
    <div style={{ border: "1px solid gray", padding: "10px", margin: "5px" }}>
      <h4>{product.name}</h4>
      <p>Price: ${product.price}</p>
      <button onClick={() => addToCart(product)}>Add to Cart</button>
    </div>
  );
}

// ShoppingCart Component
function ShoppingCart() {
  const [cart, dispatch] = useReducer(cartReducer, initialState);
  const checkoutCount = useRef(0);

  // Products available
  const products = [
    { id: 1, name: "Shoes", price: 50 },
    { id: 2, name: "Shirt", price: 30 },
    { id: 3, name: "Hat", price: 20 },
    { id: 4, name: "Bag", price: 60 }
  ];

  // useCallback functions
  const addToCart = useCallback(item => dispatch({ type: "ADD_ITEM", payload: item }), []);
  const removeFromCart = useCallback(item => dispatch({ type: "REMOVE_ITEM", payload: item }), []);
  const handleCheckout = useCallback(() => {
    checkoutCount.current += 1;
    alert(`You have checked out ${checkoutCount.current} times!`);
    dispatch({ type: "CLEAR_CART" });
  }, []);

  // useMemo to calculate total price and discount
  const totalPrice = useMemo(() => {
    const total = cart.reduce((sum, item) => sum + item.price * item.quantity, 0);
    // Apply 10% discount if total > 100
    return total > 100 ? total * 0.9 : total;
  }, [cart]);

  return (
    <div>
      <h2>Products</h2>
      <div style={{ display: "flex", gap: "10px", flexWrap: "wrap" }}>
        {products.map(product => (
          <Product key={product.id} product={product} addToCart={addToCart} />
        ))}
      </div>

      <h2>Shopping Cart</h2>
      {cart.length === 0 && <p>Cart is empty</p>}
      <ul>
        {cart.map(item => (
          <li key={item.id}>
            {item.name} - ${item.price} x {item.quantity} &nbsp;
            <button onClick={() => addToCart(item)}>+</button>
            <button onClick={() => removeFromCart(item)}>-</button>
          </li>
        ))}
      </ul>
      <h3>Total: ${totalPrice.toFixed(2)}</h3>
      <button onClick={handleCheckout}>Checkout</button>
      <p>Checkout clicked: {checkoutCount.current} times</p>
    </div>
  );
}

export default ShoppingCart;

```

App.jsx

```
import TextDisplay from "./text"
import ShoppingCart from "./shoppingcart"
function App() {
  return (
    <div>
      <TextDisplay />  
      <ShoppingCart/>
    </div>
  );
}

export default App;

```

## Output :

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a7c6437c-4efa-468b-af31-f81c292225e0" />
