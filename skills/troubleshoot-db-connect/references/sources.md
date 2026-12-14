# Sources and Version Discipline

Use installed-version documentation, evidence, and source for decisions.
Begin main cause-oriented research after the resource handoff in SKILL.md or
the complete-evidence exception defined in intake.md. Before that decision,
only the narrowly scoped verification allowed by that check may precede intake.
Mentioned-but-unread attachments or old-diag summaries do not satisfy that
gate. A failed direct artifact read calls for access/alternatives first.
The links below were checked while authoring; their version is an example,
not a recommendation to upgrade or apply its defaults to other releases.
Select the installed DBX/platform version in the documentation selector. If a
page moved, search the exact title on the official Splunk Help site and verify
the returned version. If inaccessible, say what remains unverified and use
shipped specs and supplied evidence; do not invent the missing content.

## Public documentation routing

| Question | Primary resource |
| --- | --- |
| Logs, errors, checkpoint/keystore/launcher failure leads | [Common issues for Splunk DB Connect](https://help.splunk.com/en/data-management/connect-relational-databases/deploy-and-use-db-connect/4.3/troubleshooting/common-issues-for-splunk-db-connect) |
| Diagnostic collection and archive contents | [Generate a diagnostic file](https://help.splunk.com/en/splunk-enterprise/administer/troubleshoot/9.1/contact-splunk-support/generate-a-diagnostic-file) |
| Batch/rising behavior, checkpoint storage, timestamp caveats | [Create and manage database inputs](https://help.splunk.com/en/splunk-cloud-platform/connect-relational-databases/deploy-and-use-splunk-db-connect/4.3/configure-and-manage-splunk-db-connect/create-and-manage-database-inputs) |
| Driver installation and vendor-specific authentication | [Install database drivers](https://help.splunk.com/en/data-management/connect-relational-databases/deploy-and-use-db-connect/4.3/install-splunk-db-connect/install-database-drivers) |
| Pool/fetch/batch/resource tradeoffs and deployment | [Architecture and performance considerations](https://help.splunk.com/en/splunk-cloud-platform/connect-relational-databases/deploy-and-use-splunk-db-connect/4.3/before-you-deploy/architecture-and-performance-considerations) |
| Java/runtime/logging settings | [Configure Splunk DB Connect settings](https://help.splunk.com/en/data-management/connect-relational-databases/deploy-and-use-db-connect/4.3/configure-and-manage-splunk-db-connect/configure-splunk-db-connect-settings) |
| Available diagnostic tool menus and installation requirements | [Set Up Troubleshooting Tools for DB Connect](https://help.splunk.com/en/splunk-cloud-platform/connect-relational-databases/deploy-and-use-splunk-db-connect/4.3/troubleshooting/set-up-troubleshooting-tools-for-db-connect) |
| Legal setting names and precedence | [Configuration file reference](https://help.splunk.com/en/splunk-cloud-platform/connect-relational-databases/deploy-and-use-splunk-db-connect/4.2/reference/configuration-file-reference); installed `$SPLUNK_HOME/etc/apps/splunk_app_db_connect/README/` specs |
| Effective on-disk configuration provenance | [Use btool to troubleshoot configurations](https://help.splunk.com/en/splunk-enterprise/administer/troubleshoot/9.1/first-steps/use-btool-to-troubleshoot-configurations) |

For support matrices, upgrade/downgrade, FIPS, HA and specific command/API syntax,
follow the relevant topic from that release's guide. Never infer a fixed-version
claim from an issue status or a development branch. Public documentation can
contain high-impact repair procedures; its presence does not establish that
the procedure matches this incident or authorize executing it.

## Optional internal research

Employees may use an authorized local source checkout, DBX Confluence/Atlassian
documentation, relevant Jira cases, and the DBX team Slack channel. Customers
can complete this workflow without any of these. Do not require a particular
connector/tool name, employee contact, or internal URL. Use the user's existing
authorized tools; retrieve the full relevant ticket/comments or Slack thread
where needed. No posting, issue editing or channel joining is implied.

### Identify the actual checkout

Use the exact source path supplied by the user for every Git query, either
with `git -C` or a verified working directory. Do not substitute the agent's
current directory or another similarly named clone. Read the applicable repo
instructions and record this snapshot before selecting a release to inspect:

- Repository root and absolute Git directory, to establish which clone/worktree
  was queried.
- Full HEAD commit SHA, dirty state, and attached local branch name. Use
  `symbolic-ref` for attachment: exit 0 gives the branch, exit 1 means detached
  HEAD, and other errors need investigation rather than a detached label.
- All local branches, remote-tracking refs and tags pointing **exactly at HEAD**,
  without filtering by the customer's requested release. A remote-tracking ref
  is a local pointer, not proof of the current server-side branch tip.
- `build.json` read from that HEAD commit. Working files may contain local
  edits; their version text does not establish the committed HEAD version.

```sh
git -C '/path/to/authorized-dbx-source' rev-parse --show-toplevel --absolute-git-dir
git -C '/path/to/authorized-dbx-source' rev-parse --verify 'HEAD^{commit}'
git -C '/path/to/authorized-dbx-source' symbolic-ref --quiet --short HEAD
git -C '/path/to/authorized-dbx-source' status --short --branch
git -C '/path/to/authorized-dbx-source' for-each-ref --points-at '<head-sha>' --format='%(refname)' refs/heads refs/remotes refs/tags
git -C '/path/to/authorized-dbx-source' show '<head-sha>:build.json'
```

Handle the expected detached `symbolic-ref` exit 1 without abandoning the
remaining checks. Resolve named tags with `^{commit}` when comparing commit
SHAs; an annotated tag object has its own object ID.

A detached HEAD has **no active local branch**. Report its commit and exact
matching refs/tags; if several match, list them without selecting one as the
active branch. If none match, state that no exact named ref was found. Commit
subjects such as "Merge ... into develop," build version strings, a nearest
tag/`describe` result, and branches that merely `--contains` the commit cannot
identify the active checkout. A 4.1-only ref listing says nothing about whether
a 4.4 ref matches HEAD.

If the user reports conflicting state, re-run this snapshot in the same
verified repository. Distinguish the current observation from earlier ones;
claim that the checkout changed only if observed snapshots establish a change.
Do not use speculation about a changed checkout to explain a mistaken label.
Refresh the snapshot before reporting current state after a long investigation.

### Source-version gate

Before tracing implementation, establish which code represents the installed
DBX build. The current checkout, default branch and newest release are not
implicit matches. After recording the checkout snapshot:

1. Obtain the installed DBX version from the supplied evidence. Prefer its
   exact release tag or known build commit. For a custom/hotfix build, request
   its build commit if available; matching version text alone may be insufficient.
2. Discover available tags and release refs. Branches such as
   `origin/release/3.18.x` and `origin/release/4.2.x` are candidates for those
   release lines, not proof of an exact patch. If a needed ref is absent
   locally, use an authorized remote view or fetch that specific ref when
   permitted; do not silently substitute the current checkout.
3. Resolve the selected ref to an immutable commit SHA and inspect its
   `build.json` (and available build provenance) at that SHA. Compare it with
   the installed version before reading implementation. Record the deployed
   version, selected ref, SHA, source build version and whether the match is
   exact or limited. A moving `release/4.2.x` tip can contain a later patch
   than the installed 4.2.3; prefer the matching tag/build commit.
4. Discover paths, search symbols and read files/tests at that same SHA.
   An ordinary working-tree search still reads the checked-out branch.
   Re-establish this check for each compared version in an upgrade investigation.

If only a different patch/release is available, explicitly label source
findings as comparison leads, not verified behavior of the deployed build.
Continue with evidence, version-matched docs and shipped specs while the
source gap remains; do not infer a cause or fixed version from mismatched code.

Use read-only Git views; switching branches is unnecessary for inspection.
Preserve the user's branch, detached HEAD and local edits. If execution/building
is needed, use an isolated worktree for the verified commit with existing
authorization. Useful local templates, replacing all placeholders:

```sh
git -C '/path/to/authorized-dbx-source' status --short --branch
git -C '/path/to/authorized-dbx-source' for-each-ref --format='%(refname:short)' refs/tags refs/remotes/origin/release
git -C '/path/to/authorized-dbx-source' rev-parse --verify '<candidate-ref>^{commit}'
git -C '/path/to/authorized-dbx-source' show '<resolved-sha>:build.json'
git -C '/path/to/authorized-dbx-source' ls-tree -r --name-only '<resolved-sha>'
git -C '/path/to/authorized-dbx-source' grep -n -e '<symbol-or-error>' '<resolved-sha>' -- '<verified-source-path>'
git -C '/path/to/authorized-dbx-source' show '<resolved-sha>:<verified-source-path>'
```

Report the two identities separately: **checkout** (verified path, branch or
detached HEAD, SHA, exact matches and HEAD build) and **inspected source**
(selected ref, peeled commit SHA, build version, files actually read and scope).
For example, detached HEAD matching a local `origin/release/4.4.x` ref can stay
in place while read-only `git show`/`git grep` inspect a pinned `4.1.0` tag.
Neither a narrow helper-file check nor an inventory alone establishes a full
review of that release's startup/migration paths. State what remains unchecked.

Discover source paths at the selected SHA using the exact error, documented
setting, log name or operation. Follow the relevant launcher/proxy, input and
checkpoint storage, JDBC/identity, scheduling/HA, or search/output/lookup path
and its tests. For diagnostic menus, trace database calls, HEC delivery,
search jobs and configuration writes to establish their actual effects.
Repository layout and class names vary by release; do not assume current paths.

### Confluence/Atlassian documentation

After intake, when relevant and authorized access is available, explicitly
search Confluence for DBX troubleshooting/runbooks, architecture, upgrades
and known issues. Use the Atlassian MCP Confluence search/page-read capabilities
when available, or the user's authorized equivalent. A Jira lookup alone does
not search Confluence. Start with supplied page links, then search the exact
error or symptom plus DBX version/component; broaden if necessary.

Read relevant pages, not just search snippets. Check page update date, stated
release and deployment assumptions, and distinguish a proposal from shipped
behavior. Follow useful linked pages and verify settings/fix claims against
the installed specs, matching source and release documentation. Report which
pages actually informed the finding; if search/access fails or yields nothing
relevant, state that limit and continue with accessible resources. Do not
claim a Confluence search occurred because another ticket quoted a page.

### Slack and Jira

Search Slack/Jira for the exact exception plus version/operation and recent
change, then broaden by component. Read human follow-up/resolution, not just
bot answers or snippets. Verify claimed options against shipped specs and
claimed fixes against release notes/source. Match trigger, version, topology,
and signature before treating another case as related. Slack and tickets
provide leads, not proof of this customer's cause.

Keep proprietary code, internal URLs and customer evidence out of public
reports. Translate verified implementation behavior into a version-qualified
explanation; retain permitted internal citations only in an internal handoff.
