<script lang="ts">
  import SvelteMarkdown from "@humanspeak/svelte-markdown";
  import MarkdownLink from "#lib/MarkdownLink.svelte";
  import { websiteJsonLd } from "#lib/seo.ts";

  const bio = `I'm a software engineer and builder. I owe much of my career to the Web and Open Source.

I spent my early teens tinkering with computers, flashing custom ROMs on Android phones, dual-booting Linux distros, and building small WordPress sites.

At 16, I built browser-based replicas of Windows 11 ([win11-svelte](https://win11.yashash.com/), [win11-react](https://win11.blueedge.me)). They went viral in 2021, reaching over **20M visits**, **11K GitHub stars** and [#1 on Hacker News](https://news.ycombinator.com/item?id=35896505) ([archive](https://web.archive.org/web/20230511060851/https://news.ycombinator.com/)). I'm still grateful to Vercel for sponsoring the project, and to [Guillermo Rauch](https://x.com/rauchg/status/1656493176088150017), [Eric Simons](https://x.com/EricSimons/status/1656644824190308352) and [Rich Harris](https://x.com/Rich_Harris/status/1657097805733715987) for their kind words.

After that I worked with early-stage startups, building MVPs and product systems across the full-stack.

At 18, I was lucky to join [Haast](https://haast.com) as its [founding frontend engineer](https://www.linkedin.com/posts/liamking97_ai-start-ups-score-245m-funding-windfall-activity-7101717182698459136-KD0C/) at Pre-Seed in 2023, building much of the frontend as the company grew through [Seed (Airtree A$6M)](https://www.capitalbrief.com/article/haast-raises-6-million-to-transform-compliance-with-ai-automation-24f00fee-be78-4b0b-be61-dc0019789885/) and [Series A (Peak XV $12M)](https://www.axios.com/pro/enterprise-software-deals/2026/04/09/enterprise-compliance-haast-12-m), and the product used by <strong class="whitespace-nowrap">Fortune 500s</strong>.

I'm particularly interested in building product experiences at the intersection of AI and the web.`;

  const websiteSchema = websiteJsonLd();
</script>

<svelte:head>
  <svelte:element this={"script"} type="application/ld+json">
    {websiteSchema}
  </svelte:element>
</svelte:head>

<h2>About</h2>

<img
  src="/me.webp"
  alt="Yashash Pugalia"
  class="bg-base-200 ring-base-300 float-none mx-auto mb-8 block aspect-square w-40 max-w-[45%] rounded-2xl ring-1 md:float-right md:mt-1 md:mb-4 md:ml-8 md:w-44 md:max-w-none md:w-52"
/>

<SvelteMarkdown source={bio} renderers={{ link: MarkdownLink }} />
