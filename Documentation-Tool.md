# Documentation Tool: Swagger (OpenAPI)
*Abdul Alim Rakib(AR), Sumaya Shimu Rima(SR), Tashfia Adibazaman Nizum(TA) edited this page on Jul 9, 2025 · 1 revision*  
**Author**: Abdul Alim Rakib(AR), Sumaya Shimu Rima(SR), Tashfia Adibazaman Nizum(TA)

## Swagger Documentation

### Introduction
#### What is Swagger?

Swagger is a powerful toolset for generating interactive API documentation based on the OpenAPI Specification (OAS). It enables developers to document, design, and test RESTful APIs directly from their codebase or through a specification file (YAML/JSON). Swagger provides an interactive UI (Swagger UI) where users can explore endpoints, view request/response details, and test API calls in real time.

### Basic Syntax

Swagger uses the OpenAPI Specification (OAS) format, which can be written in YAML or JSON, or generated from code comments using tools like `swagger-jsdoc`. Here’s a basic example for an Express.js route:

```javascript
/**
 * @swagger
 * /users:
 *   get:
 *     summary: Retrieve a list of users
 *     responses:
 *       200:
 *         description: A list of users
 *         content:
 *           application/json:
 *             schema:
 *               type: array
 *               items:
 *                 type: object
 *                 properties:
 *                   id: { type: string }
 *                   name: { type: string }
 */
```

or 

```javascript
/**
 * @route POST /auth/register
 * @group Auth - Operations about Auth
 * @param {string} name.body.required - User's name
 * @param {string} email.body.required - User's email
 * @param {string} password.body.required - User's password
 * @returns {object} 201 - success response
 * @returns {Error} 400 - User already exists
 */
```

### Tags and Types

Swagger supports a variety of OpenAPI tags to document APIs comprehensively. Common tags include:

- `@swagger`: Defines the API endpoint and its specifications.
- `summary`: A brief description of the endpoint’s purpose.
- `parameters`: Documents query, path, or body parameters.
- `responses`: Specifies possible HTTP response codes and their schemas.
- `components`: Defines reusable schemas for request/response bodies.
- `security`: Document authentication methods (e.g., JWT, API keys).
- `externalDocs`: Links to additional documentation or resources.

### Installation
#### How to Install Swagger?

For an Express.js project, install the necessary packages globally or locally:

**Install globally**:
```bash
npm install -g swagger-ui-express swagger-jsdoc
```

**Install for a single project**:
```bash
npm install swagger-ui-express swagger-jsdoc swagger-autogen
```

### Usage
[Click: Swagger UI Demo](https://swagger.io/tools/swagger-ui/)

#### Document

To document your Express.js API, configure Swagger in your project. Start by creating a Swagger configuration file (e.g., `swagger.js`):

```javascript
const swaggerAutogen = require("swagger-autogen")();
const app = require("./app");

const swaggerOptions = {
  info: {
    title: "API Documentation",
    version: "1.0.0",
    description: "API documentation CSE327 Next Gen Gadgets",
  },
  host: "localhost:8000/api/v1",
  schemes: ["http"],
  servers: [
    {
      url: "http://localhost:8000/api/v1",
    },
  ],
};

const outputFile = "./swagger/swagger_docs.json";
const endpointsFiles = ["./routes/**/*.js"];

swaggerAutogen(outputFile, endpointsFiles, swaggerOptions).then(() => {
  require("./server");
});
```

Integrate with your Express app (`app.js`):

```javascript
const express = require('express');
const { swaggerUi } = require("./config/swagger.config.js");
const swaggerOutput = require("./swagger/swagger_docs.json");
const app = express();

app.use("/docs", swaggerUi.serve, swaggerUi.setup(swaggerOutput));

app.listen(3002, () => console.log(`Server running on: http://localhost:${envConfig.PORT}`));
```

Add JSDoc comments above your routes to document endpoints (as shown in the Basic Syntax section). Access the documentation at `http://localhost:3002/docs`.

The more detailed your OpenAPI annotations or YAML/JSON specifications, the richer the generated documentation. However, balance detail with maintainability to avoid overwhelming your codebase.

#### Export

Generate Swagger documentation by running your Express server. The Swagger UI is automatically hosted at the specified endpoint (e.g., `/api-docs`). Alternatively, export the OpenAPI specification as a JSON file:

```javascript
const fs = require('fs');
fs.writeFileSync('./swagger.json', JSON.stringify(swaggerSpec, null, 2));
```

### Advantages and Disadvantages

#### Advantages

**Interactive Documentation**:
- **Advantage**: Swagger provides an interactive UI (Swagger UI) where developers can explore and test API endpoints directly in the browser.
- **Why it matters**: This enhances usability for developers and external API consumers, enabling real-time testing without external tools like Postman.

**OpenAPI Standard Compliance**:
- **Advantage**: Swagger adheres to the OpenAPI Specification, ensuring compatibility with a wide range of tools, including API gateways, code generators, and testing frameworks.
- **Why it matters**: Standardization simplifies integration with modern development workflows and third-party services.

**Automated Documentation Generation**:
- **Advantage**: Tools like `swagger-jsdoc` generate documentation from code comments, keeping documentation in sync with the codebase.
- **Why it matters**: Reduces manual documentation efforts and minimizes discrepancies between code and documentation.

**Broad Ecosystem Support**:
- **Advantage**: Swagger integrates with tools like Postman, AWS API Gateway, and CI/CD pipelines, and supports client SDK generation.
- **Why it matters**: Enhances collaboration across teams and streamlines API development and consumption.

#### Disadvantages

**Setup Complexity**:
- **Disadvantage**: Initial configuration, especially for large APIs, can be time-consuming and requires familiarity with OpenAPI syntax.
- **Consideration**: Invest time in setting up templates or reusable schemas to streamline future updates.

**Code Clutter**:
- **Disadvantage**: JSDoc-style comments for Swagger can make code verbose, especially in route-heavy applications.
- **Consideration**: Use a separate YAML/JSON file for complex APIs to keep code clean, or modularize comment-heavy routes.

**Learning Curve**:
- **Disadvantage**: Developers new to OpenAPI or Swagger may need time to learn its syntax and best practices.
- **Consideration**: Provide team training or use Swagger Editor to simplify specification creation.

**Maintenance Overhead**:
- **Disadvantage**: Like any documentation tool, Swagger requires updates to comments or specification files when APIs change to avoid outdated documentation.
- **Consideration**: Integrate documentation reviews into your code review process to ensure consistency.

### Summary

Swagger is an excellent choice for documenting Express.js APIs, offering interactive, standards-compliant documentation that enhances developer experience and API usability. Its ability to generate documentation from code comments or specification files makes it versatile, though it requires careful maintenance to avoid outdated or cluttered documentation. By balancing detail and simplicity, Swagger can significantly improve your project’s API documentation process.