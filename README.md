# readme.nit.ai

This repository contains a draft working README for Nitai Perez. [Issue #1](https://github.com/selfish/readme.nitai/issues/1) describes a group-leader page; [draft PR #3](https://github.com/selfish/readme.nitai/pull/3) contains a personal-first candidate under review.

## Status

[Earlier owner feedback](https://github.com/selfish/readme.nitai/pull/3#issuecomment-5057951298) supported the working-README concept and Georgia typography, not the rendered design. The current scope and render have no recorded approval. Copy, personal disclosures, social metadata, domain configuration, production deployment, and publication also require explicit owner approval.

Review the rendered draft only locally or through a sign-in-protected preview. This GitHub repository is public: preview protection and `noindex` do not make the source private.

## Development

Requires Node.js 24 or newer.

```sh
npm ci
npm run build
npx playwright install --with-deps chromium
npm test
```

Run the local development server with `npm run dev`.
