---
title: Step 2
description: Step 2 of using Brennan Brown's 11ty snippets
postType: article
tags: ["indieweb", "eleventy", "resources", "tutorial", "static-sites"]
---
Here are the snippets you will need around your site:
## Listing Posts on Your Homepage
Display your list of posts in this format:
 <pre><code>{% raw %}&lt;div class="h-feed"&gt; 
  &lt;your text element class="p-name" style="display:none;"&gt;{{ site.title }}&lt;/your text element&gt;
  &lt;div class="p-author h-card" style="display:none;"&gt;
    &lt;a class="u-url p-name" href="{{ site.url }}"&gt;{{ site.author.name }}&lt;/a&gt;
  &lt;/div&gt;
  {% for post in collections.posts | head(site.homepagePostsLimit) %}
   [YOUR POST PREVIEW FORMAT]
  {%- endfor %}
&lt;/div&gt;
{% endraw %}</code></pre>
Then style your list of posts how you want. <code>&lt;your text element&gt;</code> just means a tag like <code>&lt;h1&gt;</code> or <code>&lt;p&gt;</code>. Start by wrapping the entry style with the <code>&lt;article&gt;</code> tag.

## Snippets using /_data

Here is some information you can add to the post preview, or anywhere on your site:

### Post Information

- Post title: <code>&lt;your text element class="p-name post-title"&gt;&lt;a class="u-url" href="{{ post.url }}" data-pagefind-meta="title"&gt;{{ post.data.title }}&lt;/a&gt;&lt;/your text element&gt;</code>
- Publish date: <code>{% raw %}&lt;time class="dt-published" datetime="{{ post.date | isoDate }}"&gt;{{ post.date | readableDate }}&lt;/time&gt;{% endraw %}</code>
- Reading time: <code>{% raw %}{{ post.templateContent | readingTime }}{% endraw %}</code>
- Word count: <code>{% raw %}{{ post.templateContent | wordCount }} words{% endraw %}</code>
- Tags: <pre><code>{% raw %}{% if post.data.tags %}
  &lt;your text element&gt;
    {% for tag in post.data.tags | filterTagList %}
      &lt;a class="p-category tag tag-small" href="/tags/#{{ tag | slugify }}"&gt;{{ tag }}&lt;/a&gt;
    {% endfor %}
  &lt;your text element&gt;
  {% endif %}{% endraw %}</code></pre>
- And finally, descriptions/blurbs: <pre><code>{% raw %}&lt;your text element class="e-content"&gt;
  {{ post.data.description or (post.templateContent | excerpt(150)) }}&lt;/your text element&gt;{% endraw %}</code></pre>

### Site Info

- <code>{% raw %}{{ site.description }}{% endraw %}</code>
- <code>{% raw %}&lt;a href="{{ site.credits.projectUrl }}">{{ site.credits.project }}&lt;/a&gt;{% endraw %}</code>

### Site Stats

- <code>{% raw %}{{ collections.posts.length }} post{{ 's' if collections.posts.length != 1 }}{% endraw %}</code>
- <code>{% raw %}{{ collections.posts | totalWords }}{% endraw %}</code>

### Site Stats

### About the Author

- <code>{% raw %}{% include "partials/h-card.njk" %}{% endraw %}</code></li>

### Recent Posts

<pre><code>{% raw %}&lt;ul&gt;
  {% for post in collections.posts | head(5) %}
    &lt;li&gt;
      &lt;a href="{{ post.url }}"&gt;{{ post.data.title }}&lt;/a&gt;
    &lt;/li&gt;
  {% endfor %}
&lt;/ul&gt;{% endraw %}</code></pre>
