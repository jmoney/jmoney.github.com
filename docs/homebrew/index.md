# Homebrew

## Formula

<div class="grid cards" markdown>

{% for name, project in list_projects('jmoney', ['github-site', 'homebrew-formula']).items() %}

-   [{{ name.replace('-', ' ').title() }}]({{ project.url }})

    {{ project.description or '' }}

{% endfor %}

</div>

## Taps

<div class="grid cards" markdown>

{% for name, project in list_projects('jmoney', ['github-site', 'homebrew-tap']).items() %}

-   [{{ name.replace('-', ' ').title() }}]({{ project.url }})

    {{ project.description or '' }}

{% endfor %}

</div>
