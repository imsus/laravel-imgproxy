# Security Policy

We take security seriously. Please do **not** disclose security vulnerabilities in
public GitHub issues, discussions, or pull requests — report them privately so we
can fix the issue and coordinate disclosure with you before it is public.

## Supported Versions

We provide security fixes for the latest major release only. Each package major supports one Laravel major; when a new Laravel major ships, it gets a new package major and the previous one freezes.

| Package | Laravel | PHP | Status |
| ------- | ------- | --- | ------ |
| 2.x | 13 | ^8.4 | Supported: bug and security fixes |
| 1.x | 10–12 | ^8.2 | Frozen: no releases or fixes of any kind |

On 1.x? Upgrade to Laravel 13 and v2. See the [upgrade guide](https://imsus.github.io/laravel-imgproxy/guide/upgrading).

## Reporting a Vulnerability

If you discover a security vulnerability within Laravel imgproxy, email
[abc.imams@gmail.com](mailto:abc.imams@gmail.com) with as much of the following
as you can provide:

- The package version(s) affected.
- A description of the vulnerability and its potential impact.
- Steps to reproduce, or a proof of concept.
- Any suggested fix or mitigation.

We aim to acknowledge reports within **3 business days** and will keep you
updated as we investigate. Once a fix is prepared, we coordinate public
disclosure with you before releasing it to avoid putting users at risk.
