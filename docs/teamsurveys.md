---
title: Team Surveys
---

# Team Surveys

During the team project, every team member fills out a short survey each week about how the team is working together. The surveys help us spot problems early, so we can help before they affect the project.

Each survey opens on Sunday and is due by Saturday at 11:59pm. The link for the current week is also on the [home page](index.md#this-week).

{%- set surveys = extra.teamsurveys -%}

{% if surveys %}
<div markdown>

<table>
    <thead>
        <th><b>Survey</b></th>
        <th><b>Week</b></th>
        <th><b>Due</b></th>
        <th><b>Link</b></th>
    </thead>
    <tbody>
        {% for survey in surveys %}
        <tr>
            <td><b>{{ survey.name }}</b></td>
            <td>{{ survey.opendate }} – {{ survey.closedate }}</td>
            <td>{{ survey.deadline }}</td>
            <td>
                {% if survey.link != "" %}
                <a class="label label-aqua" href="{{ survey.link }}" target="_blank">
                    <span class="material-symbols-outlined">equalizer</span>Survey
                </a>
                {% else %}
                Not opened yet
                {% endif %}
            </td>
        </tr>
        {% endfor %}
    </tbody>
</table>

</div>
{% else %}
Coming soon!
{% endif %}
