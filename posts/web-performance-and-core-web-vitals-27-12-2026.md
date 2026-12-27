# Web Performance and Core Web Vitals: What I Found on My Own Blog
27-12-2026

**Tags:**  `web-development` `performance` `core-web-vitals` `react` `vite` `ai-bots` `seo`

The post list on this blog shows two icons. The JavaScript behind it contains 10,342 of them. I only found out after opening DevTools on my own page, and then noticed something worse: AI search bots get an empty page here. Below is what I measured, what the documentation says about it, and how to check the same things in your project.

### The Three Numbers

The limits come from [web.dev](https://web.dev/articles/vitals):

* **LCP**: when does the main content show up? Good: up to 2.5 s.
* **INP**: how fast does the page react to a click? Good: up to 200 ms.
* **CLS**: does the layout jump while loading? Good: up to 0.1.

They count for 75% of visits, separately for mobile and desktop. One good run on your own laptop proves little.

My blog list on a desktop, one run, with most files already cached: LCP 2.3 s, CLS 0.025. Both are under the limit, but 2.3 s with a warm cache is close to it, and a first visit on a phone will be slower.

I did not measure INP, because it needs real clicks. Lighthouse cannot measure it either. The docs suggest watching Total Blocking Time there instead.

### Problem 1: 10,342 Icons

One file, `App.js`, was 6.1 MB (1.6 MB after gzip). On a 10 Mbit/s connection that is over a second of downloading before the browser can even start parsing it.

Inside were four complete sets from `react-icons`: Font Awesome, Material Design, Ionicons 5 and Remix Icon. This is what you get when a whole set is imported:

```jsx
import * as Fa from "react-icons/fa";
import * as Md from "react-icons/md";

const packs = { ...Fa, ...Md };
const Icon = ({ name }) => {
  const Component = packs[name];
  return <Component />;
};
```

It is convenient, because you can pass any icon name as a string. But the bundler cannot know which name you will use, so it keeps all of them.

The [react-icons README](https://github.com/react-icons/react-icons) shows named imports, so that only the icons you use end up in the project. A small map does the job:

```jsx
import { FaGithub } from "react-icons/fa";
import { MdUpdate } from "react-icons/md";

const icons = { github: FaGithub, update: MdUpdate };
const Icon = ({ name }) => {
  const Component = icons[name];
  return <Component />;
};
```

The same four sets in an empty Vite + React project, showing four icons:

* whole sets: 6,384 kB (1,617 kB after gzip)
* four named icons: 224 kB (71 kB after gzip)

The first result is slightly bigger than my file, because the current version of the library has more icons. Nearly all of my `App.js` is icons nobody sees.

### Problem 2: The Same Question Asked 31 Times

Posts on this blog live in a GitHub repository and the page loads them from there. The list has 31 posts, and the page asked GitHub for the content of the `postImages` folder 31 times. Once per post, always the same URL.

The [GitHub docs](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api) give 60 requests per hour to one IP address without logging in, and 5,000 with a token. Over the limit you get a 403 or 429. The browser cache answered most of my repeats, so nothing broke.

There is a detail I did not know. When GitHub answers "nothing changed" (304), the request is free [only if it was authorized](https://docs.github.com/en/rest/using-the-rest-api/best-practices-for-using-the-rest-api). My visitors are not logged in, so for them it still counts. And a token cannot go into front-end code, because anyone could read it there.

The list can be fetched once, above the posts, and passed down:

```jsx
const [images, setImages] = useState([]);

useEffect(() => {
  fetch("https://api.github.com/repos/KamilDziuk/blog/contents/postImages")
    .then((res) => {
      if (!res.ok) throw new Error(`GitHub API: ${res.status}`);
      return res.json();
    })
    .then(setImages)
    .catch(console.error);
}, []);

return posts.map((post) => (
  <Post key={post.name} post={post} images={images} />
));
```

### Problem 3: Big Covers in Small Cards

Every cover is 1536x1024, and the card displays it at 298x199. That is about 26 times more pixels than the card needs on a regular screen. A 600 px version for the list would still look sharp on a high-density display.

Most of my images had no `width` and `height`. [web.dev](https://web.dev/lazy-loading/) recommends them on every image, because the browser can then reserve space before the file arrives.

The same page advises against lazy loading for images that are visible right away. On my blog every image had `loading="lazy"`, including the first row of covers. The fix is one condition:

```jsx
<img
  src={cover}
  width="600"
  height="400"
  loading={index < 3 ? "eager" : "lazy"}
  alt={title}
/>
```

It also helps explain why 14 of 31 covers were downloaded before I scrolled. On a fast connection Chrome starts loading lazy images 1,250 px before they appear on the screen.

This one is not urgent. My LCP element was the intro paragraph, not an image, so smaller covers would not make it appear sooner.

### Problem 4: AI Bots See an Empty Page

People now ask ChatGPT or Claude instead of opening ten search results. To be quoted there, a page has to be readable for their bots. Two things can go wrong.

**The bot is blocked before it reaches you.** Browsers have nothing to do with this. It happens at the CDN, the firewall or the host:

* Cloudflare: on domains added since September 15, 2026, training bots and AI agents are blocked by default on pages with ads. Search bots are allowed ([changelog](https://developers.cloudflare.com/changelog/post/2026-07-01-ai-traffic-options/)).
* Vercel and Netlify: nothing is blocked by default, but there is a setting for it ([comparison of hosts](https://www.vanessafox.com/ai-crawler-settings-by-host-and-cdn-cloudflare-fastly-akamai-wp-engine-shopify-and-more/)).
* Squarespace: there is a checkbox, off by default (same comparison).

**The bot gets in and finds nothing.** This was my case. My site has no `robots.txt`, and under [RFC 9309](https://datatracker.ietf.org/doc/html/rfc9309) a missing file means that bots may read everything. But the HTML that the server sends has no text at all, not even a `<title>`. React adds everything later.

Google runs JavaScript. [Vercel and MERJ](https://vercel.com/blog/the-rise-of-the-ai-crawler) checked other bots in December 2024 and found that those from OpenAI, Anthropic and Perplexity download JavaScript files but do not run them. For them this blog is one blank page.

There is a second catch. My address looks like `/#/blog`, and the part after `#` is never sent to the server. "Read more" is a button, not a link. The [Google docs](https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics) advise against both: use normal addresses instead of `#`, and `<a>` elements with `href`, because Google finds links only there.

The fix is to create a plain HTML file for every post during the build:

```javascript
// prerender.js - run after "vite build"
import { mkdir, writeFile } from "node:fs/promises";
import { marked } from "marked";

const api = "https://api.github.com/repos/KamilDziuk/blog/contents/posts";
const res = await fetch(api);
if (!res.ok) throw new Error(`GitHub API: ${res.status}`);

for (const file of await res.json()) {
  const markdown = await (await fetch(file.download_url)).text();
  const title = markdown.match(/^#\s+(.+)$/m)?.[1] ?? file.name;
  const safeTitle = title.replaceAll("&", "&amp;").replaceAll("<", "&lt;");
  const dir = `dist/posts/${file.name.replace(".md", "")}`;

  await mkdir(dir, { recursive: true });
  await writeFile(
    `${dir}/index.html`,
    `<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width">
  <title>${safeTitle}</title>
</head>
<body><article>${marked.parse(markdown)}</article></body>
</html>`
  );
}
```

Install `marked`, set the build command to `vite build && node prerender.js`, and link to `/posts/post-name/` with a normal `<a href>`. The site has to be rebuilt after each new post.

You only need `robots.txt` if you want different rules for different bots. Each company has separate ones for search and training:

* `OAI-SearchBot` is ChatGPT search. Block it and your page is not shown in search answers.
* `GPTBot` is OpenAI training. Block it and your content is not used for training.
* `ChatGPT-User` opens a page when a user asks. `robots.txt` may not apply to it.
* `Claude-SearchBot` is Claude search. Block it and your page is not indexed for search.
* `Claude-User` opens a page when a user asks. Block it and Claude cannot open your page for that user.
* `ClaudeBot` is Anthropic training. Block it and future content is left out of training.

Source: [OpenAI](https://developers.openai.com/api/docs/bots) and [Anthropic](https://support.claude.com/en/articles/8896518). For example, yes to search, no to training:

```txt
User-agent: OAI-SearchBot
User-agent: Claude-SearchBot
User-agent: Claude-User
Allow: /

User-agent: GPTBot
User-agent: ClaudeBot
Disallow: /
```

In a Vite project the file goes into the [`public` folder](https://vite.dev/guide/assets). If you are fine with training too, skip the second group. OpenAI says that search can take about 24 hours to notice a change. And remember that `robots.txt` is a request, not a lock: the RFC says it is not a form of access control.

### Try It on Your Page

**1. Find your LCP element.** Paste this into the console:

```javascript
new PerformanceObserver((list) => {
  const last = list.getEntries().at(-1);
  console.log(Math.round(last.startTime), "ms", last.element);
}).observe({ type: "largest-contentful-paint", buffered: true });
```

If it is text, look at your JavaScript and CSS first. If it is an image, start with the image.

**2. Find repeated requests.**

```javascript
const seen = {};
performance.getEntriesByType("resource").forEach(({ name }) => {
  seen[name] = (seen[name] || 0) + 1;
});
console.table(Object.entries(seen).filter(([, count]) => count > 1));
```

If GitHub is on that list, check how many requests you have left:

```bash
curl https://api.github.com/rate_limit
```

**3. Find your heaviest file.** Open the Network tab, tick "Disable cache", reload and sort by size. In a Vite project, `npx vite-bundle-visualizer` shows what is inside the bundle.

**4. Search your code for `import * as`.** With icon sets this is the first thing I would check.

**5. Find images without dimensions.**

```javascript
console.log(document.querySelectorAll("img:not([width]), img:not([height])"));
```

**6. Check what a bot sees.** Press `Ctrl + U` and search for a sentence from your post. If it is not in the source, bots that skip JavaScript cannot read it.

**7. Check if a bot is blocked.** In PowerShell use `curl.exe`:

```bash
curl -I -A "GPTBot" https://your-site.com
```

A 403 or 429 when the page opens normally in the browser means something is probably blocking it. A 200 is a good sign, not proof, because some firewalls also check the IP address.

**8. Change one thing and measure again.** If you change five things at once, you will not know which one helped.

### What I Am Fixing First

Icons first, because it should be a small change and it removes most of the JavaScript. Then plain HTML for the posts, because there is no point in writing for a search that cannot read me. The repeated request and the covers can wait.

### Documentation

* [Web Vitals](https://web.dev/articles/vitals) and [lazy loading of images](https://web.dev/lazy-loading/), web.dev
* [JavaScript SEO basics](https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics), Google
* [Rate limits](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api) and [best practices](https://docs.github.com/en/rest/using-the-rest-api/best-practices-for-using-the-rest-api), GitHub REST API
