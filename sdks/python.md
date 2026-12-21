# Python

## Install

Configure the [environment](../guides/configuration/environment.md#variables) before you start.

{% content-ref url="../guides/configuration/README.md" %}
[setup](../guides/configuration/README.md)
{% endcontent-ref %}

{% include "../guides/.gitbook/includes/next-steps.md" %}

## Retries

The client retries `429` and `5xx` responses up to three times, with exponential backoff.
