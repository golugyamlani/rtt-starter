# React + TypeScript + Tailwind Starter Template

This is a pre-configured starter template for new web projects, designed to provide a solid foundation for building modern, scalable, and maintainable applications.

## Tech Stack

This template is built with the following core technologies:

*   **Vite:** A next-generation frontend tooling that provides a faster and leaner development experience.
*   **React:** A JavaScript library for building user interfaces.
*   **TypeScript:** A typed superset of JavaScript that compiles to plain JavaScript.
*   **Tailwind CSS:** A utility-first CSS framework for rapidly building custom designs.
*   **React Router:** A standard library for routing in React.

## How to Use This Template

To get started with this template, follow these simple steps:

1.  **Clone the new repository:**
    ```bash
    git clone <your-repo-url>
    ```
2.  **Install dependencies:**
    ```bash
    npm install
    ```
3.  **Start the development server:**
    ```bash
    npm run dev
    ```

## Project Structure Explained

The project structure is organized as follows:

*   `src/assets`: Holds all static assets like images, icons, and fonts.
*   `src/components/ui`: Contains reusable UI components like buttons, inputs, and modals.
*   `src/components/layout`: Includes layout components like the navbar, footer, and sidebar.
*   `src/constants`: Stores constant values used throughout the application, such as site configuration.
*   `src/data`: Intended for storing static data, such as JSON files or mock data.
*   `src/hooks`: Contains custom React hooks.
*   `src/pages`: Holds the main pages of the application.
*   `src/styles`: Contains global styles and Tailwind CSS configuration.
*   `src/types`: Defines TypeScript types and interfaces.
*   `src/utils`: Includes utility functions used across the application.

## Development Workflow

### Adding a New Page

1.  Create a new directory in `src/pages` for your new page (e.g., `src/pages/Contact`).
2.  Create an `index.tsx` file inside the new directory with your page component.
3.  Add a new route for your page in `src/App.tsx`.

### Editing Content

To edit static content, you can modify the files in the `src/data` directory. For example, you could create a `siteData.ts` file to store text content and import it into your components.

### Changing Theme Colors

To change the theme colors, you can extend the Tailwind CSS configuration in `tailwind.config.ts`. For example, you can add new colors to the `theme.extend.colors` object:

```typescript
// tailwind.config.ts
export default {
  theme: {
    extend: {
      colors: {
        primary: '#FF6363',
        secondary: '#63B3ED',
      },
    },
  },
  plugins: [],
}
```
