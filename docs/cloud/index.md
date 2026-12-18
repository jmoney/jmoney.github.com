---
hide:
  - navigation
---

# Cloud

## AWS

<div class="grid cards" markdown>

{% for name, project in list_projects('jmoney', ['github-site', 'aws']).items() %}

-   [{{ name }}]({{ project.url }})

    {{ project.description or '' }}

{% endfor %}

</div>

## Fastly

<div class="grid cards" markdown>

{% for name, project in list_projects('jmoney', ['github-site', 'fastly']).items() %}

-   [{{ name }}]({{ project.url }})

    {{ project.description or '' }}

{% endfor %}

</div>

## Snowflake

<div class="grid cards" markdown>

{% for name, project in list_projects('jmoney', ['github-site', 'snowflake']).items() %}

-   [{{ name }}]({{ project.url }})

    {{ project.description or '' }}

{% endfor %}

</div>
