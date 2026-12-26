# URL Parser

Split a web address into protocol, host, port, path, query parameters and fragment. Inspect repeated parameters without visiting the link.

**[Try the live online demo](https://xnian.app/text/url-parser/?utm_source=github&utm_medium=referral&utm_campaign=url_parser)**

## Run locally

Requires Node.js 24 and npm.

```sh
npm ci
npm run dev
```

Open http://localhost:4321/. Use `npm run build` to generate a static site in `dist/`.

## How to use this tool

1. **Try it.** Paste a complete HTTP or HTTPS address. Query values are decoded individually. Leave private links and access tokens out.

## Frequently asked questions

### What happens when a key appears twice?

Both entries appear in their original order, even if their values differ.

## License

[MIT](LICENSE). Third-party npm packages retain their own licenses.
