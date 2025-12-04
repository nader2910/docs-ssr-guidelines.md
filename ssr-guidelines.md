# Next.js Server-Side Rendering (SSR): Developer Guidelines

## 1. What Is SSR in Next.js?
Server-Side Rendering (SSR) means the page is rendered on the server on every request.  
This approach improves SEO, enables dynamic data fetching, and reduces initial page load time.

Next.js (App Router) uses **Server Components** by default, which makes SSR easy and efficient.

---

## 2. When Should We Use SSR?
Use SSR when:
- Data is request-specific (cookies, headers, auth session)
- Data must always be fresh
- The page is SEO-critical

Avoid SSR when:
- Content is mostly static → prefer Static Generation (SSG/ISR)
- The page is fully interactive after hydration → use Client Components

---

## 3. How SSR Works in the App Router
In the `/app` directory:
- Components are **Server Components** by default
- You can fetch data directly inside the component using async/await
- SSR is triggered automatically when using `cache: "no-store"`

### Example: SSR Page (`app/page.tsx`)
```tsx
async function getData() {
  const res = await fetch("https://api.example.com/data", {
    cache: "no-store",
  });

  if (!res.ok) throw new Error("Failed to fetch data");
  return res.json();
}

export default async function HomePage() {
  const data = await getData();

  return (
    <main>
      <h1>Server-Side Rendered Page</h1>
      <pre>{JSON.stringify(data, null, 2)}</pre>
    </main>
  );
}


