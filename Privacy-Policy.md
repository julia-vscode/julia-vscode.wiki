# Overview

Help improve the Julia VS Code extension by sending usage statistics and exceptions to the team.

If you don't want to send any of this information to the team, please follow the instructions below to disable these features.

# Collected data

If the ``julia.enableTelemetry`` setting is configured to be ``true``, anonymous, non-identifying usage and error data is sent to the development team.

When the ``julia.enableExtendedCrashReports`` setting is configured to be ``true``, stack traces from errors in the extension are sent to the development team. Those stack traces can contain identifying information, for example filenames.

This information is collected and sent via Azure Application Insights.

# Disabling telemetry

The ``julia.enableTelemetry`` setting controls whether any data is sent to the development team. If this setting is ``false``, no data will be sent. If you don't want any telemetry sent to the development team, make sure this setting is ``false``.

# Default Opt-out and opt-in behavior

The default value for ``julia.enableTelemetry`` is ``true``, i.e. you have to explicitly opt-out if you want the anonymous, non-identifying telemetry to be disabled.

The default value for ``julia.enableExtendedCrashReports`` is ``null``, which means that no extended error information is sent. You have to explicitly opt-in to extended crash report telemetry. Users will be prompted to make a choice for this setting in the UI.

The default choices here are loosely inspired by the [Firefox Data Collection policy](https://wiki.mozilla.org/Firefox/Data_Collection).

# Use of the collected data

The collected data is used to improve the julia VS Code extension. We don't sell the information. We might sometimes publish anonymous statistics (for example number of users etc.)
