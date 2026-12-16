# Support only the latest Laravel major, one package major per Laravel major

Each package major supports exactly one Laravel major: v2 is Laravel 13 on PHP ^8.4. When a new Laravel major ships, it gets a new package major (Laravel 14 → v3), and the previous package major freezes with no further releases or security fixes.

**Why:** this was decided knowing v2's package code already runs on Laravel 12 and PHP 8.3. A December 2026 check found nothing in `src/` that needs Laravel 13 or PHP 8.4 (the real floor is PHP 8.3, for typed class constants), and the suite passed on Laravel 12 with Pest 4. The blocker is the dev toolchain: Pest 5 and its plugins need PHP 8.4 and Laravel 13.23+. Widening would mean a split CI matrix, with Pest 4 on the older rows and Pest 5 on the rest, to serve Laravel 12 for its last ~10 weeks of security support (it ends on 24 February 2027). One Laravel major and one toolchain per package major keeps maintenance small for a solo maintainer.

**Considered and rejected:**

- **Add Laravel 12 to v2.** The cost is cheap but ongoing: a second test toolchain, and a support promise for a Laravel major already in security-only mode.
- **Lower the PHP floor to ^8.3.** The same Pest 4 split, for apps that run Laravel 13 on PHP 8.3.
- **Resume security fixes on v1 until Laravel 12's end of life.** v1 stays frozen; the README and `.github/SECURITY.md` say so plainly.
- **Support the latest two Laravel majors in v2.** Rejected for the same toolchain reason.

**Consequences:**

- Laravel 10–12 apps can only use v1, which is frozen. The README support table and `.github/SECURITY.md` state this.
- Don't "fix" the PHP `^8.4` or Laravel `^13` constraints just because the code would run on older versions; they are the policy, not a technical limit.
- Dropping a Laravel major always means a new package major, never a minor.
