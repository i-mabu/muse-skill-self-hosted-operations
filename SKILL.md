# Self-Hosted Service Operations

## Deploy without replaying the past

- Treat every restart as an initial sync, not only the first boot. Suppress outbound transitions from the first poll after any restart so existing records are absorbed silently instead of being re-announced as new or updated.

- Treat a change to a content hash, deduplication key, or change-detection rule as a replay risk in its own right. Before deploying it, replay the production data set against the new rule and count how many existing records would flip to new or updated, because that count is what downstream consumers will receive.

- Hold downstream delivery in dry-run, or pause the consuming bots and webhooks, through the first poll after a deploy that touches detection, hashing, or event state. Release delivery only after the transition counts look like a normal interval rather than a backlog.

- Check the outward side effects after every production deploy or restart before reporting completion. Look at what the bots actually posted, which notifications fired, and what subscribers received, because a healthy process with zero errors can still have re-sent old alerts.

- Match file ownership and permissions to the service account before swapping a deployment into place, and verify them on the staged tree rather than after the restart. Transferred files that arrive with restrictive modes cause a restart loop that only shows up once the old version is already replaced.

- Restart only the components that changed when the rest can keep running, and confirm each restarted component reaches its ready state with a stable restart count. A component that is up at the moment of the check may still be crash-looping between checks.

- Give commands the user must paste into a terminal one at a time, or as a single paste-safe line, with the expected output marker named. Multi-line blocks can collapse into one line when pasted and turn the next command into arguments of the first.

## Consolidate or retire hosts without revivals

- Inventory every host in the move, not only the destination. For each host list running services, systemd units and timers, process-manager definitions including saved process lists, cron entries, and every monitor, guard, or watchdog that can restart a service or send a notification.

- Disable the source host's monitoring and auto-restart for a service before stopping or migrating that service, and update saved process-manager state in the same pass. A guard left running on the source will revive stopped services, fight the destination copy, and keep sending failure alerts for work that moved on purpose.

- Confirm the keep and stop lists by exact service name before narrowing what runs, mapping nicknames and group names to the actual units and processes with the user when a name could mean more than one thing.

- Verify completion on every host, not only the destination. Check that stopped services stay stopped through at least one monitor interval, that no duplicate copy is logged in anywhere, and that no failure or restart notifications fire from a retired host before reporting the consolidation done.

- When the user reports that a monitor or service is still running, check every host before explaining it as intentional. The copy they are seeing may be the source host's leftover rather than the destination's deliberate one.

- Audit for lost material after a consolidation before the source hosts expire. Compare environment files, units, timers, process definitions, databases, uploads, and server-only changes against the backup manifest, and copy dormant tools the user wants kept in a stopped and disabled state rather than leaving them only on a host about to disappear.

- Make a preservation copy before the source expires instead of asking first when the copy is reversible, changes no running service, sends nothing outward, and fits the destination. Copy it, verify it by hash or count, then report it and ask whether to keep or delete it. An unanswered question on the expiry day loses the only copy, while a copied backup can always be deleted later. Ask first only when the copy is large enough to strain the destination, costs money, or would move sensitive material somewhere new.

## Rebuild a host and retire services on schedule

- Decide the rebuilt host's internal configuration before the rebuild window, including plan size, which services stay resident, container or host placement, backup, and how each port is exposed. When new contracts are suspended and only rebuilding the same server is possible, treat the rebuild as the one move and settle those choices while the old system still runs.

- Split provider panel work from your work when the panel blocks automation, such as a captcha. Give the user a short stage list with the completion signal for each stage, let them operate the panel, and use long provider waits, such as image saving or a plan change, for independent parallel work instead of idling or asking for status.

- After a rebuild, verify the whole surface before reporting done. Check every container or service is up with no double running between container and host definitions, auto-recovery survives a reboot, each port binds only where intended with public listeners listed and narrowed, monitoring checks match the new placement, and the management console opens and operates at desktop and phone width, including scroll behaviour, grouped pages, file roots with their real write permissions, and log rendering without mojibake or raw escape codes.

- For a service retirement at an exact time, prove the stopping path before the time arrives, including connection and approval access, and disable auto-restart as above. Verify afterwards that it stayed stopped and that services meant to continue still run, and report the outcome as unknown rather than done when access was still pending.

## Renew within payment means that actually work

- Treat the budget and the payment means the user states as hard constraints, and plan inside them first with consolidation and stop lists. Do not keep proposing routes the user has said they cannot use, and do not reintroduce an excluded route in a new guise.

- Verify a payment route end to end for the exact product before recommending it, from the provider's current official terms or the actual checkout screen. A payment method that can be connected or selected is not necessarily eligible to pay for that product, such as stored-balance or gift-card charges, and that distinction decides whether the route works at all.

- State what is verified, what is only a question the user raised, and what remains uncertain about eligibility, reflection timing, and expiry handling. Never present a payment workaround as certain or as the surest option on inference alone.

- When the exact expiry time is unknown, plan to finish before the expiry date rather than on it, and prepare the renewal steps so they can run the moment a pending transfer or charge reflects.

## Monitor without nagging

- Record a baseline at cutover covering process states, restart counts, and error counts, and compare each later check against that baseline and the last known good check.

- Report only material new changes during the monitoring window, and ask any question about an unexplained change once, then carry it silently into the final summary if it stays unanswered.

- When a check cannot run because an approval or connection is pending, say so once with the time of the last good check, distinguish unknown health from confirmed abnormality, and stay silent on repeats until access returns or the window ends.

- Close the monitoring window with one summary covering stability, unresolved questions, and the cleanup items that still need the user's approval.

- Design reminders the product itself sends for the stagnant case, not only the prompt case. Aggregate everything due into one message, back off the repeat intervals with a cap, mention only on the first notice, and provide a done action for when detection lags or misses, so several slow services cannot stack up separate nags while nothing is progressing.

## Register and back up what goes live

- When a service or a server-only change goes live, register it with monitoring, backup, and rebuild notes in the same pass, including its environment file, unit, state, and tests, and verify a snapshot actually contains them.

- Report a backup with evidence a person can judge, such as file counts, original and stored sizes, and restored database integrity, not only that the job succeeded, because encrypted objects alone do not show that real files are inside.

- Keep a server-only change recoverable from the backup or a pre-change archive, and name that recovery path when reporting, because redeploying from the repository would silently erase it.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with the custom-connector setup skill, or build a custom connector.

## Alternatives for better results

- Rehearse the deploy on a copy of the production database and configuration first when the change touches migrations, detection rules, or delivery, and compare the transitions it produces against a normal interval.

- Measure real resource use on the user's hosts before recommending a smaller or cheaper configuration, instead of estimating from specifications alone. Present costs in the billing unit the user asked for or would actually commit to, such as a one-month term, and label an annual total divided by twelve as a conversion rather than presenting it as the monthly price.
