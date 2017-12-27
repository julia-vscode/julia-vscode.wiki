# Overview

Help improve the Julia VS Code extension by sending usage statistics and exceptions to the team.

If you don't want to send any of this information to the team, please follow the instructions below to disable these features.

# Collected data

If either the ``julia.enableTelemetry`` or the ``julia.enableCrashReporter`` setting are configured to be ``true``, the following information is collected and sent to the development team:

* The unique VS Code machine id (``vscode.env.machineId``),
* A unique VS Code session id (``vscode.env.sessionId``),
* The version of VS Code (``vscode.version``),
* The version of the julia extension,
* Location information (city, state and country/region),
* The client IP address,
* Operating system and
* Device type.

When the ``julia.enableTelemetry`` setting is configured to be ``true``, the following additional information is collected and sent to the development team:

* Usage data about features in the extension and
* Performance measurements about operations in the extension.

When the ``julia.enableCrashReporter`` setting is configured to be ``true``, the following additional information is collected and sent to the development team:

* Exception type and message and
* Stack traces. We try to remove identifying information from stack traces but some of the stack traces are collected by the underlying framework we use and might sometimes still contain identifying information.

This information is collected and sent via Azure Application Insights.

# Configuring telemetry

The ``julia.enableTelemetry`` and ``julia.enableCrashReporter`` setting control whether the julia VS Code extension sends information to the development team. Note that changes to both settings only take effect *after* you have restarted VS Code.

# Use of the collected data

The collected data is used to improve the julia VS Code extension. We don't sell the information. We might sometimes publish anonymous statistics (for example number of users etc.)
