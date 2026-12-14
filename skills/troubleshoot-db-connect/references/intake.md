# Guided Intake and Collection

Apply SKILL.md's three-way gate: answer directly from complete evidence,
continue within explicitly stated resource limits, or ask for resources and
wait. This guide supplies the completeness test and first-reply wording.

## Is everything needed already available?

Review supplied material first. It is complete only when relevant version,
host/runtime, configuration and incident facts establish the cause, distinguish
downstream symptoms, and support a specific correction for that setup. Its
scope, effects, rollback and recovery check must be clear, with no unresolved
fact that could change the cause or fix. Do not demand every possible detail
or a diag when these conditions are met; omit intake and role questions.

When customer facts are complete, narrowly scoped, read-only verification
against authoritative version-matched docs or supplied source is allowed.
If that reveals missing facts or uncertainty, return to resource intake before
broader research or recovery planning. Completeness is not permission for live
changes.

Partial readable logs, familiar errors, confident findings, a case number or
old-diag summaries with timestamps/line numbers are not proof of completeness
or an availability answer. Only inspected material establishes its contents;
even a real diag may exclude current KV/runtime state. If access fails, explain
the gap and request accessible evidence rather than trying more case systems
or diagnosing from the access failure.

## First reply when resources are needed

Use a short offer to help rather than a formal assessment. Say "log messages,"
"configuration files," "where DB Connect runs" and "source code," avoiding
"excerpts," "sanitized configuration," "topology," "any subset" and Git jargon
in this request. Adapt the example to ask only missing facts. For a mentioned
but inaccessible diag, lead with its file/folder path or attachment access,
then the alternatives; inspect it before requesting separate collection.

> I'll help investigate this and look for a fix. A few more details will help
> me narrow down the cause.
>
> What is failing, and what did you expect instead? When did it start,
> including timezone, and did anything change beforehand? "Unknown" is fine.
>
> Please send what you can from this list, or anything else useful:
>
> - **A diagnostic package (diag):** its file or local folder path, if you
>   have one. I'll check its logs/settings first. Use your approved private
>   Support channel for a full package.
> - **Log messages, screenshots, or configuration files:** include the exact
>   error and surrounding lines/time; don't collect these separately if in the diag.
> - **A support case or Jira issue:** its link, details, attachments and steps tried.
> - **A Slack conversation:** a thread link (message menu > Copy link), channel
>   name or relevant messages.
> - **Versions and where DB Connect runs:** DB Connect's version is under
>   **Manage Apps**, Splunk's under **About**. Share the server name and role
>   if known; otherwise I can help identify them from your files/details.
> - **DB Connect source code, for Splunk employees with access:** a folder path or
>   repository link. I'll find the version matching your installation.
>
> Please remove passwords, tokens and other secrets before sharing. If these
> items aren't available, we can start with what you know. I can explain how
> to find details or collect a diag in a separate walkthrough.

Do not replace these choices with `btool`, log/KV exports or reproduction.
Keep Confluence for authorized internal research after intake, not this list.
Do not send users to another Splunk administrator or require Git knowledge.
An old or reportedly incomplete diag may still help; a pasted proposal for
replay and a fresh diag is neither an intake opt-out nor production permission.

If role/access is unclear, add one optional question in the same reply:

> Are you a DB Connect user/admin, another Splunk employee, a Support engineer
> or a DB Connect developer? This helps me tailor the steps; you can skip it.

Use this to adapt explanations/resources, not infer permissions. Never require
a job title, employee access, all listed items or an answer to this optional
question. **End the turn and wait for the resource answer.**

## Extra guidance when needed

- DBX Data Lab lists Inputs, Outputs and Lookups; Configuration lists Connections
  and Identities. Use a consistent affected name with sensitive details removed.
- General settings show Java configuration; newer releases have Java Diagnostic.
  Use evidence.md to establish the actual DBX runtime, not the shell default.
- Effective configuration may come from a deployment app other than
  `splunk_app_db_connect`; identify its source, not just one file's contents.
- Cases and internal resources are optional. Do not create/edit/post a case or
  Slack message just to begin, or upload proprietary source into a customer case.

## Diagnostic walkthrough, when requested

Use the installed platform's version of the [Splunk diag guide](https://help.splunk.com/en/splunk-enterprise/administer/troubleshoot/9.1/contact-splunk-support/generate-a-diagnostic-file).

Collection writes files and consumes disk/I/O. Check free space and approved
data handling before starting.

1. Confirm the affected DBX host and real installation directory. Run its
   executable with an account authorized to administer that instance;
   do not assume `SPLUNK_HOME` is set:

   ```sh
   "$SPLUNK_HOME/bin/splunk" diag
   ```

   Windows PowerShell, substituting the real installation path:

   ```powershell
   & 'C:\Program Files\Splunk\bin\splunk.exe' diag
   ```

2. Note the printed archive path, collection time/timezone, node role, incident window
   and reported exclusions/errors.
3. Preserve the original evidence. Review and share through the approved secure
   case channel; do not upload automatically or promise automatic sanitization.
   Logs/diags may contain SQL, parameters, identifiers and authentication data;
   use a copy with secrets removed for shared extracts, not a public archive dump.

Without managed Cloud shell access, use the existing Cloud/Support collection
process; do not suggest managed-service SSH or assume another administrator
is available. A customer-managed forwarder needs its own evidence. Offer
relevant log messages/configuration files if a full diag cannot be shared.

## After handoff

Extract facts and coverage from supplied artifacts before asking again;
separate reported findings, inspected contents and unverified live state.
Request only explained residual gaps or proceed within stated limits. An
availability answer such as "only these log messages are available; continue"
ends the menu; "the diags contain old logs" in an initial report does not.

Rank a few causes from observations without invented probabilities. Ask one or two discriminating checks:
one/all inputs or nodes, preview/scheduled run, before/after a change, DBX/shell
Java. Query plans, resource metrics and cluster state are conditional needs,
not a questionnaire. Keep unknowns visible; never turn limited evidence into
a confirmed diagnosis or repeat the welcome/resource menu at every follow-up.
