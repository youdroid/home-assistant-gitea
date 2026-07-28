# Gitea repository tracker

Home Assistant component to feed Home Assistant component to feed all your repositories on Gitea.

## Installation
1. Install this component by copying [these files](https://github.com/youdroid/home-assistant-gitea/tree/master/custom_components/gitea) to `custom_components/gitea/`.
2. Install the card: [Entity attributes](https://github.com/custom-cards/entity-attributes-card)
3. Add the code to your `configuration.yaml` using the config options below.
4. Add the card code to your `ui-lovelace.yaml`. 
5. **You will need to restart after installation for the component to start working.**

### Options

| key | default | required | description
| --- | --- | --- | ---
| token | | yes | Your Gitea token [(Find your Gitea token)](https://wiki.debian.org/Gitea)
| host |  | yes | The host which Gitea is running on.
| protocol |  | yes | The HTTP protocol used by Gitea.
| port |  | yes | The port which Gitea is running on.
| repositories |  | yes | A List of your repositores you want to track that contain repository path.

### Attributes

| Attribute | Description |
| --- | --- |
| `Repository`, `ID`, `Owner`, `Description` | Repository identity |
| `Branch`, `Size`, `Stars`, `Watchers`, `Forks` | Repository metadata |
| `isPrivate`, `isMirror`, `Repository Url`, `Updated at` | Repository metadata |
| `Open issues` | Number of open issues |
| `Last Issue Title`, `Last Issue Link`, `Last Issue Status` | Most recent issue |
| `All Issues` | JSON list of issues |
| `Open pull requests` | Number of open pull requests |
| `Last Pull Request Title`, `Last Pull Request Link`, `Last Pull Request Status` | Most recently updated pull request, any state |
| `All Pull Requests` | JSON list of `{id, number, state, title, url, merged}` every open pull request, then recently updated ones, up to 30 |
| `Action runs` | Total number of Actions workflow runs |
| `Last Action Run Title`, `Last Action Run Link`, `Last Action Run Status`, `Last Action Run Conclusion` | Most recent workflow run. `Status` is progress (`completed`, `in_progress`), `Conclusion` is the outcome (`success`, `failure`) |
| `All Action Runs` | JSON list of `{id, number, title, status, conclusion, event, branch, workflow, url}`  the 10 most recent runs |

The `All ...` attributes are JSON strings, so templates need to decode them first:

```jinja
{% set pulls = state_attr('sensor.gitea_crazy_repo', 'All Pull Requests') | from_json %}
```

Action run attributes require Gitea 1.24 or newer; older versions fall back to a reduced set of fields, and repositories with Actions disabled simply report no runs.

## Exemples

### Example for minimal config needed in configuration.yaml:
```yaml
    sensor:
      - platform: gitea
        token: YOUR_GITEA_TOKEN
        host: localhost
        protocol: http
        port: 80
        repositories:
          - path: 'user/crazy_repo'
```
### Example for ui-lovelace.yaml:
```yaml
    - type: custom:entity-attributes-card
      title: Gitea repository 
       heading_name: Attributes
       heading_state: States
       filter:
         include:
           - key: sensor.gitea_crazy_repo.*
```
### Multiple repositories for configuration.yaml:
```yaml
    sensor:
      - platform: gitea
        token: YOUR_GITEA_TOKEN
        host: localhost
        protocol: http
        port: 80
        repositories:
          - path: 'user/crazy_repo'
          - path: 'user/awesome_repo'
          - path: 'user/amazing _repo'

```

### PR/Actions Card

A single card summarising every tracked repository: the outcome of its latest Actions
workflow run, the last ten runs as coloured dots, and its open pull requests

![Status card in the light and dark themes](images/lovelace-card.png)

```yaml
type: markdown
title: Gitea
content: |
  {% set repos = [
    'sensor.gitea_crazy_repo',
    'sensor.gitea_awesome_repo'
  ] %}
  {%- set style = {
    'success':   ('#4caf50', 'mdi:check-circle'),
    'failure':   ('#f44336', 'mdi:alert-circle'),
    'cancelled': ('#9e9e9e', 'mdi:cancel'),
    'skipped':   ('#9e9e9e', 'mdi:debug-step-over')
  } %}
  {%- set grey = '#8c8c8c' -%}
  <table role="presentation" width="100%">
  {%- for e in repos if states(e) not in ['unknown', 'unavailable'] %}
  {%- set runs = (state_attr(e, 'All Action Runs') or '[]') | from_json %}
  {%- set pulls = (state_attr(e, 'All Pull Requests') or '[]') | from_json %}
  {%- set open_pulls = pulls | selectattr('state', 'eq', 'open') | list %}
  {%- set last = runs[0] if runs else none %}
  {%- set colour, icon = style.get(last.conclusion if last else '', ('#ff9800', 'mdi:progress-clock')) %}
  {%- if not loop.first %}
  <tr><td colspan="3"><hr></td></tr>
  {%- endif %}
  <tr><td width="34" valign="top"><font color="{{ colour }}" size="5"><ha-icon icon="{{ icon }}"></ha-icon></font></td>
  <td valign="top"><a href="{{ state_attr(e, 'Repository Url') }}"><b>{{ state_attr(e, 'Repository').split('/')[1] }}</b></a>
  <font color="{{ grey }}">&nbsp;{{ states(e) }}</font><br>
  {%- if last %}
  <font color="{{ grey }}"><a href="{{ last.url }}">{{ (last.workflow or 'workflow').split('@')[0] }} #{{ last.number }}</a> · {{ last.event }} · {{ state_attr(e, 'Action runs') }} runs</font><br>
  {%- for r in runs[:10] %}<font color="{{ style.get(r.conclusion, ('#ff9800', ''))[0] }}">&#9679;</font>{% endfor %}
  {%- else %}
  <font color="{{ grey }}">no action runs</font>
  {%- endif %}
  {%- if open_pulls %}
  {%- for p in open_pulls[:3] %}
  <br><font color="{{ grey }}"><ha-icon icon="mdi:source-pull"></ha-icon></font>&nbsp;<a href="{{ p.url }}">#{{ p.number }}</a>&nbsp;{{ p.title | truncate(52) | e }}
  {%- endfor %}
  {%- if open_pulls | count > 3 %}
  <br><font color="{{ grey }}">&nbsp;&nbsp;&nbsp;+{{ open_pulls | count - 3 }} more</font>
  {%- endif %}
  {%- endif %}
  </td>
  <td align="right" valign="top" width="54">{% if open_pulls %}<font color="#03a9f4"><b>{{ state_attr(e, 'Open pull requests') }}</b>&nbsp;PR</font>{% else %}<font color="{{ grey }}">&nbsp;</font>{% endif %}</td></tr>
  {%- endfor %}
  </table>
```