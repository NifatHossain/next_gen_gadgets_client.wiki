# JavaScript Coding Standard & Naming Conventions

---

## 1. General Naming Guidelines
- **Be specific**, so that another person can easily understand where and how the entity is used.  
   Bad: `dt_str`, `m_opt`  
   Good: `data_structure`, `menu_options`
- When using **CamelCase**, **capitalize all letters** in abbreviations.  
   Example: `getHTTPServerConfig()`

---

## 2. Files, Packages & Modules (React + Next.js)

- **File Names**:
  - Use `kebab-case.js` or `kebab-case.tsx` for general files.
    - Example: `user-profile.js`, `api-client.ts`
  - For React components, use `PascalCase.jsx` if the file exports a single component.
    - Example: `UserProfile.jsx`, `LoginForm.tsx`
  - For React custom hoomks, use `camelCase.jsx` 
    - Example: `UseGetCurrentUser.jsx`, `useGetTopProducts.jsx`

- **Folders**:
  - Use `kebab-case/` for directory names.
    - Example: `components/`, `user-pages/`, `form-hooks/`


---

## 3. Classes
- Use **PascalCase** for class names.  
   Example: `UserProfile`, `ProductModel`
- Example structure:
  ```js
  class ProductModel {
    constructor(id, name) {
      this.m_productId = id;
      this.m_productName = name;
    }
  }
  ```

## 4. Variables
- Use **camelCase** for variables and functions.
- Use **snake_case** only if following a specific legacy or data format from database.
  example:
   const userData = {
     first_name: "Alice", // From backend or API
	 last_name: "Smith"
    }
- **Non-public** variables: Prefix with underscore `_`.
  ```js
  class Dog {
    constructor(name, age) {
      this.name = name;
      this._age = age;
    }
  }
  ```

---

## 5. Methods
- Method names: lowercase for single words, or `camelCase` for multiple.
- Use underscore `_` prefix for **private/internal** methods.

  ```js
  class Calculator {
    constructor() {
      this.result = 0;
    }

    _add(num) {
      this.result += num;
    }
  }
  ```

---

## 6. Method Arguments
- Always use `this` to refer to instance variables.
- Name arguments clearly and specifically.

  ```js
  class Car {
    constructor(make, model) {
      this.make = make;
      this.model = model;
    }
  }
  ```

---

## 5. Passing Props in React Components

### Naming Conventions

- Use **camelCase** for all prop names.
- Use **descriptive names** that reflect the data type or role.
- Avoid abbreviations unless they are widely understood (e.g., `id`, `url`).

```jsx
Good:
<UserCard userName={name} profileImageUrl="img.png" />

Bad:
<UserCard UN={name} imgurl="img.png" />
```
### Destructuring Props
```jsx
function UserCard({ userName, profileImageUrl }) {
  return (
    <div>
      <img src={profileImageUrl} />
      <p>{userName}</p>
    </div>
  );
}
```

---

## 7. Functions
- Function names in **camelCase**.  
   Example: `getUserProfile()`, `calculateTotalPrice()`

---

## 8. Constants
- Use **UPPER_CASE_WITH_UNDERSCORES** for constants.  
   Example: `MAX_RETRIES`, `API_BASE_URL`

---

## 9. Specific Naming Conventions
- **Boolean** variables/methods: Use `is`, `has`, `can`, `should` prefixes.  
   Example: `isVisible`, `hasPermission`
- **Plural** names for collections:  
   Example: `users`, `products`
- Use `Count` suffix for number indicators:  
   Example: `likeCount`, `commentCount`, `productCount` //this refers number of likes or comments

---

# Code Layout and Formatting

---

## 1. Indentation
- Use **2 spaces** per level.
- Prefer **spaces** over tabs.

---

## 2. Maximum Line Length
- **Limit lines to 80–100 characters**.
- Break long lines using logical breaks:
  ```js
  const totalPrice = basePrice
    + taxAmount
    + shippingFee
    - discount;
  ```

---

## 3. Blank Lines
- **2 blank lines** before top-level functions and class declarations.
  **Bad example:**
```js
	function start() {
  	  console.log("Starting...");
	}
	class Engine {
  	  run() {
    	    console.log("Running...");
  	  }
	}
  ```
  **Good Example:**
  ```js
	function start() {
  	  console.log("Starting...");
	}


	class Engine {
  	  run() {
    	    console.log("Running...");
  	  }
	}
```
- **1 blank line** between methods in a class.
  **Bad example:**
```js
    class Calculator {
	  add(x, y) {
		return x + y;
	  }
	  subtract(x, y) {
		return x - y;
	  }
	}
 ```
  **Good Example:**
  ```js
    class Calculator {
  	  add(x, y) {
        return x + y;
      }

      subtract(x, y) {
        return x - y;
      }
    }
```
- When writing comments for logical sections use blank lines to separate otherwiswe do not seperate.
  **Example(without comment):**
```js
    function processInput(input) {
      const trimmed = input.trim();
      const parsed = parseInt(trimmed);
      return isNaN(parsed) ? 0 : parsed;
    }
```
  **Example(with comments):**
  ```js
    function processInput(input) {
      // Step 1: Clean input
      const trimmed = input.trim();
    
      // Step 2: Parse to number
      const parsed = parseInt(trimmed);
    
      // Step 3: Final check and return
      return isNaN(parsed) ? 0 : parsed;
    }
```
---

## 4. Whitespace Rules
- **No spaces** inside parentheses or brackets:  
  Right: `func(a, b)`  
  Wrong: `func( a , b )`
- **No space** before comma/semicolon/colon:  
  Right: `if (x === 1) return;`  
  Wrong: `if (x === 1 ) return ;`
- Add spaces **around** operators:  
  Right: `x = y + z`  
  Wrong: `x=y+z`
- **Use consistent spacing** on both sides of a binary operator.
  Right: 
    `let a=10+5;`
    `let b =a*2;`
  Wrong:
    `let a = 10 + 5;`
	`let b = a * 2;`

---

## 5. Docstrings / swagger-jsdoc Comments
Use [swagger-jsdoc](https://swagger.io/docs/) for documenting:
```js
/**
 * Calculate total price including tax.
 * @param {number} base - Base price
 * @param {number} taxRate - Tax rate
 * @returns {number} Total price
 */
function calculateTotal(base, taxRate) {
  return base + base * taxRate;
}
```

---

## 6. Comments
- Keep comments **accurate** and **up-to-date**.
- Write **meaningful** comments that explain *why*, not *what*.
  ```js
  correct:
  // Refresh token before expiry to avoid auth error
  wrong:
  //Refresh token before expiry
  ```

---

## 7. Access Modifiers (Using Convention)
- **Public**: `this.data`  
- **Protected**: `_data`  
- **Private**: `#data` (native JS private fields)
  ```js
  class User {
    #password; // truly private field

    constructor(name, password) {
      this.name = name;
      this.#password = password;
    }

    getName() {
      return this.name;
    }
  }
  ```

---