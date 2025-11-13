# React Native Shopping Cart with Redux

This is a sample React Native mobile application that demonstrates a simple shopping cart functionality using modern Redux with Redux Toolkit.

## 🚀 Key Features

-   **Product Listing**: Fetches and displays a list of products from a mock API.
-   **Add to Cart**: Users can add products to their shopping cart.
-   **Cart Management**: View items in the cart, update quantities, or remove items.
-   **Asynchronous Operations**: Handles loading, success, and error states for API calls.
-   **Memoized Selectors**: Optimizes performance by preventing unnecessary re-calculations of derived data (like cart total).

## 🛠️ Technologies Used

-   **Framework**: [React Native](https://reactnative.dev/)
-   **State Management**: [Redux Toolkit](https://redux-toolkit.js.org/)
-   **Navigation**: [React Navigation](https://reactnavigation.org/)
-   **Debugging**: [Reactotron](https://github.com/infinitered/reactotron)
-   **Linting & Formatting**: ESLint & Prettier

## 📂 Project Structure

The project is organized with a clear separation of concerns:

```
/src
├───components/     # Reusable UI components (ProductCard, CartItem)
├───screens/        # Top-level screens (ProductListScreen, CartScreen)
└───store/          # Redux Toolkit setup
    ├───cartSlice.js      # Reducers and actions for the cart
    ├───productsSlice.js  # Reducers and actions for products
    └───index.js          # Store configuration
```

## ⚙️ Getting Started

### Prerequisites

Ensure you have completed the [React Native development environment setup](https://reactnative.dev/docs/set-up-your-environment) for your specific OS.

### Installation

1.  Clone the repository:
    ```sh
    git clone https://github.com/ReynardFM/Lab7-React-Native.git
    ```
2.  Navigate to the project directory:
    ```sh
    cd Lab7-React-Native
    ```
3.  Install dependencies:
    ```sh
    npm install
    ```

### Running the Application

1.  **Start the Metro Server**:
    ```sh
    npm start
    ```
2.  **Run on a device/emulator**:
    Open a new terminal and run one of the following commands:

    -   **For Android**:
        ```sh
        npm run android
        ```
    -   **For iOS**:
        ```sh
        npm run ios
        ```

The app should now be running on your selected emulator or physical device.