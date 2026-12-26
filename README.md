# WordPress Repository Index

> A curated, community-maintained index of public repositories, official directories, and learning resources for WordPress developers, site builders, and contributors.

WordPress Repository Index is a reference list of trustworthy places to find WordPress code, documentation, and learning material. Every entry points to a public, stable source: an official WordPress.org directory or handbook, the WordPress GitHub organization, or a clearly labelled community project. It is a starting point, not an exhaustive directory of every WordPress repository.

## Table of Contents

- [How to Use This Index](#how-to-use-this-index)
- [Themes](#themes)
- [Plugins](#plugins)
- [Blocks and Block Editor](#blocks-and-block-editor)
- [Headless WordPress](#headless-wordpress)
- [Tooling and Development](#tooling-and-development)
- [Learning Resources](#learning-resources)
- [Adding Your Own Repository](#adding-your-own-repository)
- [License](#license)

## How to Use This Index

- **Pick a category.** Themes, plugins, blocks, headless setups, tooling, and learning resources each have their own section.
- **Read the Type column.** *Official* entries are maintained by the WordPress project (WordPress.org or the WordPress GitHub organization). *Community project* entries are independently maintained open-source projects listed in the WordPress.org plugin directory or on their own public site.
- **Check before you adopt.** For any third-party theme, plugin, or repository, review the last update date, WordPress and PHP compatibility, license, and code before using it on a live site.
- **Links change.** Entries are checked when added or updated, but projects move and retire. If a link is broken or outdated, please open an issue or submit a pull request.

Inclusion in this index is for reference only and is not an endorsement. No entry is sponsored, and this index contains no affiliate or referral links.

## Themes

| Resource | Type | Description |
| --- | --- | --- |
| [WordPress Theme Directory](https://wordpress.org/themes/) | Official directory | Browse and filter free themes reviewed by the WordPress.org team, including block themes and classic themes. |
| [Theme Handbook](https://developer.wordpress.org/themes/) | Official handbook | End-to-end guide to building themes: templates, styles, `theme.json`, patterns, and submission requirements. |
| [Classic Themes](https://developer.wordpress.org/themes/classic-themes/) | Official handbook | How PHP-template classic themes work, including the template hierarchy and template parts. |
| [Theme Security](https://developer.wordpress.org/themes/advanced-topics/security/) | Official handbook | Escaping, sanitization, and other security practices for theme code. |

## Plugins

| Resource | Type | Description |
| --- | --- | --- |
| [WordPress Plugin Directory](https://wordpress.org/plugins/) | Official directory | Search free plugins; check active installs, ratings, last-updated dates, and compatibility before installing. |
| [Plugin Handbook](https://developer.wordpress.org/plugins/) | Official handbook | How to structure plugins, use hooks and APIs, build admin screens, and prepare for the WordPress.org review. |
| [Plugin Security](https://developer.wordpress.org/plugins/security/) | Official handbook | Common vulnerability patterns and secure coding practices for plugin authors. |
| [Classic Editor](https://wordpress.org/plugins/classic-editor/) | Official plugin | Restores the previous editor and the classic edit screen for sites that depend on them. |

## Blocks and Block Editor

| Resource | Type | Description |
| --- | --- | --- |
| [Block Editor Handbook](https://developer.wordpress.org/block-editor/) | Official handbook | Central documentation for the block editor: architecture, tutorials, how-to guides, and reference material. |
| [How-to Guides](https://developer.wordpress.org/block-editor/how-to-guides/) | Official docs | Task-focused guides for building blocks, block themes, and editor extensions. |
| [Package Reference](https://developer.wordpress.org/block-editor/reference-guides/packages/) | Official reference | Reference for the `@wordpress/*` JavaScript packages used to build blocks and editor features. |
| [Get started with create-block](https://developer.wordpress.org/block-editor/getting-started/devenv/get-started-with-create-block/) | Official tutorial | Scaffold a new block plugin with the `@wordpress/create-block` tool. |
| [Block Pattern Directory](https://wordpress.org/patterns/) | Official directory | Ready-made block patterns you can copy into posts, pages, or themes. |
| [Gutenberg plugin](https://wordpress.org/plugins/gutenberg/) | Official plugin | Try new block editor features before they are merged into a WordPress release. |
| [Gutenberg repository](https://github.com/WordPress/gutenberg) | Official repository | Source code, issue tracker, and release notes for the block editor and block library. |

## Headless WordPress

Headless (or decoupled) WordPress uses WordPress to manage content while a separate front end renders it through an API. The official references below cover the API layer; the front-end framework or language is your choice.

| Resource | Type | Description |
| --- | --- | --- |
| [REST API Handbook](https://developer.wordpress.org/rest-api/) | Official handbook | Core REST endpoints, authentication, response schema, and how to extend the API. |
| [Common APIs Handbook](https://developer.wordpress.org/apis/) | Official handbook | Reference for common WordPress APIs, including HTTP requests, metadata, and options. |
| [WPGraphQL](https://www.wpgraphql.com/) | Community project | Open-source GraphQL server for WordPress, also listed in the [plugin directory](https://wordpress.org/plugins/wp-graphql/) with source on [GitHub](https://github.com/wp-graphql/wp-graphql). |

## Tooling and Development

| Resource | Type | Description |
| --- | --- | --- |
| [WordPress GitHub organization](https://github.com/WordPress) | Official organization | Home of WordPress core development, Gutenberg, Playground, and other official projects. |
| [wordpress-develop](https://github.com/WordPress/wordpress-develop) | Official repository | Canonical development repository for WordPress core, including tests and build tooling. |
| [WordPress Playground](https://playground.wordpress.net/) | Official tool | Run WordPress in the browser with no server; useful for testing themes, plugins, and blocks. Source is on [GitHub](https://github.com/WordPress/wordpress-playground). |
| [WP-CLI](https://wordpress.org/cli/) | Community project | Command-line interface for managing WordPress: updates, database operations, scaffolding, and multisite. Source is on [GitHub](https://github.com/wp-cli/wp-cli). |
| [WordPress Coding Standards](https://github.com/WordPress/WordPress-Coding-Standards) | Official repository | PHP_CodeSniffer rules for checking code against WordPress PHP coding conventions. |
| [Plugin Check](https://github.com/WordPress/plugin-check) | Official tool | Automated checks that help plugin authors meet WordPress.org requirements. Also available in the [plugin directory](https://wordpress.org/plugins/plugin-check/). |
| [Performance Lab](https://github.com/WordPress/performance) | Official repository | Performance features and tools from the WordPress Performance Team. Also available in the [plugin directory](https://wordpress.org/plugins/performance-lab/). |
| [Advanced Administration Handbook](https://developer.wordpress.org/advanced-administration/) | Official handbook | Practical guidance for installing, configuring, securing, and maintaining WordPress sites. |
| [Security](https://developer.wordpress.org/advanced-administration/security/) | Official handbook | Hardening, monitoring, and recovering WordPress installations. |
| [Performance and Optimization](https://developer.wordpress.org/advanced-administration/performance/) | Official handbook | Caching, optimization, and benchmarking guidance for faster sites. |

## Learning Resources

| Resource | Type | Description |
| --- | --- | --- |
| [Learn WordPress](https://learn.wordpress.org/) | Official | Free courses, workshops, lesson plans, and quizzes for beginners through developers. |
| [WordPress Documentation](https://wordpress.org/documentation/) | Official | End-user documentation for installing, publishing, using the block editor, and managing a site. |
| [Developer Resources](https://developer.wordpress.org/) | Official | Hub for developer handbooks, code reference, and APIs. |
| [WordPress News](https://wordpress.org/news/) | Official | Release announcements and project updates. |
| [WordPress.tv](https://wordpress.tv/) | Official | Recorded WordCamps, meetups, and conference talks curated by the community. |
| [Make WordPress](https://make.wordpress.org/) | Official | Meet the contribution teams and find ways to contribute to the project. |
| [WordCamp Central](https://central.wordcamp.org/) | Official | Find upcoming WordCamps and local WordPress events. |
| [WordPress Support Forums](https://wordpress.org/support/forums/) | Official | Community support forums for WordPress core, themes, and plugins. |
| [WordPress Showcase](https://wordpress.org/showcase/) | Official | A curated gallery of sites built with WordPress for inspiration. |
| [Openverse](https://openverse.org/) | Official | Search openly licensed images and audio for posts and sites; an open-source project in the WordPress ecosystem. |
| [WordPress Jobs](https://jobs.wordpress.net/) | Official | Job board for WordPress-related roles and projects. |

## Adding Your Own Repository

This index is open to public, WordPress-related repositories from anyone. To suggest an addition:

1. Fork this repository and create a branch, for example `add/my-project`.
2. Add one row to the end of the table in the best-fitting category, following the existing format:

   ```markdown
   | [Your Project Name](https://github.com/your-username/your-project) | Community project | One or two sentences on what it does and who it helps. |
   ```

3. Open one pull request per addition and briefly describe what the resource is and why it belongs in the index.
4. If no category fits, open an issue proposing a new category before editing the tables.

### What Gets Accepted

- The project is public, directly related to WordPress, and the link works without a login or payment.
- The resource is open source or freely available under a clear license; GPL-compatible licensing is preferred for WordPress code.
- The project is actively maintained, with recent commits, releases, or documentation updates.
- The description is factual and neutral, with no marketing language, affiliate links, referral codes, or tracking parameters.
- The entry is not a duplicate and links to the canonical project page or repository.

Maintainers may edit descriptions for length and neutrality. Entries are kept at maintainer discretion and may be removed if a project becomes unmaintained or unavailable.

Found a broken link or outdated entry? Open an issue or submit a pull request that updates or removes it.

## License

Documentation and index content in this repository are licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). See [LICENSE](LICENSE) for the full legal text. You may share and adapt the material for any purpose, provided you give appropriate credit and indicate if changes were made.

Linked resources are not part of this repository and remain under their own licenses. WordPress is a trademark of the [WordPress Foundation](https://wordpressfoundation.org/); this index is an independent community reference and is not affiliated with or endorsed by the WordPress project or the WordPress Foundation.
