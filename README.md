# Buyū - Learn. Discover. Invest Halal.

Welcome to Buyū, a Next.js application designed for Halal investments. This project is built with Next.js, TypeScript, and Tailwind CSS, providing a modern and efficient development experience.

## Getting Started

To get the development server running, execute the following command:

```bash
npm run dev
```

Once the server is running, you can view the application by opening the web preview in your IDE.

## Project Structure

Here's a brief overview of the key files and directories in this project:

- **`.idx/dev.nix`**: Defines the development environment using Nix. This file ensures that all developers have a consistent set of tools and dependencies.
- **`src/app/layout.tsx`**: The root layout of the application. All pages are rendered within this layout.
- **`src/app/page.tsx`**: The main page of the application.
- **`public/`**: Contains static assets such as images and fonts.
- **`package.json`**: Lists the project's dependencies and defines the available scripts.
- **`tailwind.config.ts`**: The configuration file for Tailwind CSS.

## Environment Configuration

This project uses IDX to define and manage the development environment. The configuration is located in the `.idx/dev.nix` file. This approach ensures a reproducible and consistent environment for all developers.

For more information on how to customize the environment, please refer to the [IDX documentation](https://developers.google.com/idx/guides/customize-idx-env).

## Learn More

To learn more about the technologies used in this project, please visit the following resources:

- [Next.js Documentation](https://nextjs.org/docs)
- [React Documentation](https://react.dev/)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
