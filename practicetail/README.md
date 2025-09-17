# Learn Tailwind with plain HTML (no React)

Goal: Use normal `.html` files to practice Tailwind, with IntelliSense and hot reload, inside this Vite project.

## Prerequisites

- Node.js LTS installed
- VS Code
- VS Code extension: “Tailwind CSS IntelliSense” (by Tailwind Labs)

## 1) Start the dev server

```powershell
# from this folder
cd tailwind/practicetail
npm install
npm run dev
```

Open the URL shown (usually http://localhost:5173).

## 2) Create a plain HTML page at the project root

Create `login.html` next to `index.html`(aleady created and dummy file) (do NOT place it under `src/` or `public/`).
add the below script in the header
```html      
<script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
```

Example:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
    <title>Login (HTML + Tailwind)</title>
  </head>
  <body class="min-h-screen bg-gray-50 p-6">
    <main class="mx-auto max-w-sm space-y-6">
      <h1 class="text-2xl font-bold">Practice Tailwind</h1>

      <form class="space-y-4 bg-white p-4 rounded-lg shadow">
        <div>
          <label class="block text-sm font-medium mb-1">Email</label>
          <input
            class="w-full rounded border px-3 py-2 outline-none focus:ring-2 focus:ring-blue-500"
            type="email"
            placeholder="you@example.com"
          />
        </div>
        <div>
          <label class="block text-sm font-medium mb-1">Password</label>
          <input
            class="w-full rounded border px-3 py-2 outline-none focus:ring-2 focus:ring-blue-500"
            type="password"
            placeholder="••••••••"
          />
        </div>
        <button
          class="w-full rounded bg-blue-600 px-3 py-2 font-semibold text-white hover:bg-blue-700"
        >
          Sign in
        </button>
      </form>
    </main>
  </body>
</html>
```

Now visit:

- Dev: http://localhost:5173/login.html

You can add more pages the same way (`about.html`, `playground.html`, etc.). Each one must include the script which was mentioned above



## 3) Useful tips

- Keep your plain HTML files at the project root so Vite processes them (multi-page mode).
- Don’t put these HTML pages under `src/` or `public/` if you want Vite + PostCSS (Tailwind) processing and hot reload.


That’s it—edit your HTML, Tailwind classes update live, and IntelliSense works.
