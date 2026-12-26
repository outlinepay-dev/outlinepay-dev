### OutlinePay / PluginMark

We build payment infrastructure at [OutlinePay](https://outlinepay.com) (Arandu Payments LLC, New York) and run [PluginMark](https://pluginmark.com), an automated compatibility and reliability lab for WooCommerce payment plugins.

**Why you are seeing a PR from this account**

We run payment plugins inside isolated WordPress and WooCommerce test stores against simulated processor APIs (slow responses, 500s, HTML error pages, webhook retries, and interrupted checkouts). When we reproduce a real bug that affects live merchants, we submit a minimal fix with reproduction steps.

Any security issue we spot is always reported privately to the processor, never on public GitHub.

**For payment processors**

If you maintain a WooCommerce payment plugin and want private pre-release checkout and outage testing before each release (no API keys, no repository access, free 30-day pilot), see [pluginmark.com/for-processors](https://pluginmark.com/for-processors) or email [hello@outlinepay.com](mailto:hello@outlinepay.com).
