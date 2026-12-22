# Authentication and Security

## Current authentication status

This repository is a static HTML, CSS, and JavaScript portfolio hosted with GitHub Pages. It does not currently implement application-level authentication.

There are no login or registration forms, authentication endpoints, server-side user records, password storage, sessions, JWTs, refresh tokens, or OAuth flows in the current application.

## Request flow

1. A visitor opens the public GitHub Pages URL.
2. GitHub Pages serves the static site files.
3. The browser loads `index.html`, `style.css`, and `script.js`.
4. The browser runs the JavaScript for navigation and scroll animations.
5. No application login check or credential exchange occurs.

## Credentials and tokens

The portfolio does not collect or process visitor passwords. It does not issue or store application access tokens or refresh tokens. GitHub account authentication used by the repository owner to manage source code is separate from visitors viewing the public website.

Do not place GitHub personal access tokens, passwords, private API keys, or other secrets in HTML, CSS, JavaScript, or any other publicly served file. Browser-side code is visible to every visitor.

## If authentication is added later

A real account system requires a trusted authentication provider or a backend. The browser should use the provider's supported sign-in flow; privileged secrets must remain server-side. Use secure, provider-recommended session handling, enforce authorization on the server for protected data and actions, and never treat a hidden frontend element as access control.

Suitable options for a future project include a managed authentication provider such as Firebase Authentication or Supabase Auth, or a carefully designed backend. Choose based on the features the site actually needs.

## Scope

This document describes the repository's current implementation, not a claim that GitHub Pages itself has no platform-level security. GitHub handles repository and hosting access separately from this portfolio's application code.
