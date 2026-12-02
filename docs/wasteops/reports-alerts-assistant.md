# Reports, alerts and the assistant

## Reports

WasteOps has reports on collection, coverage, fleet, attendance and exceptions. They use the same calculations as the
dashboards and only show data for your project.

1. Open **Reports** and pick a report.
2. Set the period and filters.
3. Print it, or export it to CSV.

[![Reports, Analytics: the list of reports, each with a one-line description](img/reports.png){ .wo-shot loading=lazy }](img/reports.png)

## Alerts

WasteOps checks for problems every minute: low coverage, runs not generated, vehicles offline, documents expiring,
maintenance due and more. The bell in the top bar shows new alerts.

1. Filter by severity (critical, warning, info), status or type.
2. **Acknowledge** an alert to show you are dealing with it. It stays open.
3. **Resolve** it when it is fixed. Some alerts, such as a vehicle offline, resolve themselves when the problem clears.

[![Alerts: counts by severity, filters, and each alert with Acknowledge, Resolve and Comment](img/alerts.png){ .wo-shot loading=lazy }](img/alerts.png)

## The assistant

Ask about vehicles, their status and your reports in plain language, by text or voice, in English or an Indian
language. Open it from the top bar on any page.

- Type a question or pick an example. To speak, hold the microphone button and let go to send, or tap it once to start
  and again to send.
- Check the cards and lists under the answer, or use **Open in WasteOps** to see the full page.
- Say "take me to" a page to open it.
- Use the thumbs up or down to tell us whether an answer was right.

!!! info "What the assistant does with your questions"
    The assistant only reads data, and only what you are allowed to see; it never changes anything. Your questions
    are sent to Anthropic's API to be answered. Voice, and questions in Indian languages, go to Sarvam AI to be
    transcribed, translated and spoken; no audio is kept. Every question is recorded in WasteOps' history.
