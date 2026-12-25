# e-plantshopping

A simple React application where users can browse plants and manage their shopping cart.

## Features

- View available plants.
- Add plants to the cart.
- Increase or decrease item quantities.
- Remove plants from the cart.
- View the total number of items in the cart.
- See the total cart price.

## Built With

- React
- Redux Toolkit
- React-Redux
- JavaScript

## How to Use

1. Browse the plants.
2. Select **Add to Cart** for any plant you want.
3. Open the cart to view your selected plants.
4. Use the **+** and **-** buttons to change quantities.
5. Select **Remove** to remove a plant from the cart.
6. Check the cart quantity and total price.

## How It Works

Redux Toolkit stores the cart items so the product list and cart can share the same information.

- `addItem` adds a plant to the cart.
- `updateQuantity` changes the quantity of a plant.
- `removeItem` removes a plant from the cart.