---
hide:
  - navigation
---

# Homebrew

## Formula

<div class="grid cards" markdown>

{% for name, project in list_projects('jmoney', ['github-site', 'homebrew-formula']).items() %}

-   [{{ name }}]({{ project.url }})

    {{ project.description or '' }}

{% endfor %}

</div>

## Taps

<div class="grid cards" markdown>

{% for name, project in list_projects('jmoney', ['github-site', 'homebrew-tap']).items() %}

-   [{{ name }}]({{ project.url }})

    {{ project.description or '' }}

{% endfor %}

</div>
