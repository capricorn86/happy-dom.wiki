# Server Renderer

[@happy-dom/server-renderer](https://github.com/capricorn86/happy-dom/tree/master/packages/@happy-dom/server-renderer) is a tool for using [Happy DOM](https://github.com/capricorn86/happy-dom) for server-side rendering (SSR) or as a static site generation (SSG).

The benefit of using this tool compared to other SSR and SSG solutions, is that it is not tied to a specific framework. For example, you can use React, Vue, Angular and Lit on the same page. The page is rendered as a whole and outputted as HTML.

This tool uses a worker pool by default to render multiple pages in parallel. Each worker can also render multiple pages in parallel that shares resources.

## Installation

```bash
npm install @happy-dom/server-renderer --save-dev
```

## Usage

### Command Line

See all available command line arguments in the [Command Line Documentation](https://github.com/capricorn86/happy-dom/wiki/Server-Renderer-CLI-Arguments).

#### Example

This will output the result to the file `./happy-dom/render/gb/en/index.html`.

```bash
happy-dom-sr "https://example.com/gb/en/"
```

<details>
  <summary>Show more command line examples</summary>

#### Configuration File

This will output the result to the file `./happy-dom/render/gb/en/index.html`.

Read more about the configuration file in the [Command Line Documentation](https://github.com/capricorn86/happy-dom/wiki/Server-Renderer-CLI-Config-File).

```bash
happy-dom-sr --config=<path-to-config-file> "https://example.com/gb/en/"
```

#### Virtual Server

This will setup a virtual server that serves the content from the directory "./build" for requests towards "https://example.com/{cc}/{lc}/".

The result will be saved to the file "./happy-dom/render/gb/en/index.html".

```bash
happy-dom-sr --browser.fetch.virtualServer="https:\/\/example\.com\/[a-z]{2}\/[a-z]{2}\/"|"./build" "https://example.com/gb/en/"
```

#### Proxy Server

This will start a proxy server that proxies requests from "http://localhost:3000" to "https://example.com".

```bash
happy-dom-sr --server --server.targetOrigin="https://example.com"
```

#### Debugging

Some pages may have never ending timer loops causing the rendering to never complete or there may be other issues preventing the page from rendering correctly. You can enable debugging by adding the flag "--debug".

Setting the log level to 4 (debug) will provide with even more information (default is 3).

Note that debug information is collected after the page rendering has timed out. The default rendering timeout is 30 seconds and can be changed using the flag "--render.timeout".

```bash
happy-dom-sr --debug --logLevel=4 "https://example.com/gb/en/"
```

</details>

### JavaScript

See all available configuration options in the [API Documentation](https://github.com/capricorn86/happy-dom/wiki/ServerRenderer).

#### Example

```javascript
import { ServerRenderer } from "@happy-dom/server-renderer";

const renderer = new ServerRenderer({
	// Your configuration options
});

const result = await renderer.render(["https://example.com/gb/en/"]);

// The rendered HTML
console.log(result[0].url);
console.log(result[0].content);
```

<details>
  <summary>Show Javascript examples</summary>

#### Virtual Server

This will setup a virtual server that serves the content from the directory "./build" for requests towards https://example.com/{cc}/{lc}/.

The result will be saved to the files "./index_gb.html" and "./index_us.html".

```javascript
import { ServerRenderer } from "@happy-dom/server-renderer";

const renderer = new ServerRenderer({
	browser: {
		fetch: {
			virtualServers: [
				{
					url: /https:\/\/example\.com\/[a-z]{2}\/[a-z]{2}\//,
					directory: "./build",
				},
			],
		},
	},
});

await renderer.render([
	{
		url: "https://example.com/gb/en/",
		outputFile: "./index_gb.html",
		headers: { "X-Test": "true" },
	},
	{ url: "https://example.com/us/en/", outputFile: "./index_us.html" },
]);
```

#### Keeping the Workers Alive

When used on a server, you may want to keep the workers alive between renders to avoid the overhead of starting new workers.

```javascript
import { ServerRenderer } from "@happy-dom/server-renderer";

const results = await renderer.render(
	["https://example.com/gb/en/", "https://example.com/us/en/"],
	{ keepAlive: true }
);

for (const result of results) {
	console.log(result.url);
	console.log(result.content);
}

// When you are done with rendering, close the workers
await renderer.close();
```

#### Proxy Server

Start a proxy server that proxies requests from http://localhost:3000 to https://example.com.

```javascript
import { ServerRendererServer } from "@happy-dom/server-renderer";

const server = new ServerRendererServer({
	server: {
		serverURL: "http://localhost:3000/gb/en/",
		targetOrigin: "https://example.com",
	},
});
await server.start();
```

</details>
