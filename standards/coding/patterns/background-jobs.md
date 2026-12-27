# Background jobs and scheduling

Status: outline. The rules are not written yet.

## Covers

Scheduled jobs, queues, retries, and sync between a device and the server.

## Keep

Already done well in a project. These become rules.

- Jobs are safe to run twice, and take the current time as an input so they
  can be tested. (Jiwar API)
- Work that may fail without harming the user's action runs unawaited and
  never breaks that action. (Jiwar app)
- A sync has an overlap guard and can resume from where it stopped.
  (Beeaitch)
- Checks already in flight are merged, with an injectable timer. (Beeaitch)

## Rule out

Seen in project code. The standard must prevent these.

- Timers inside the web process with no lock, so two servers run the job
  twice.
- One failing job stopping the jobs after it.
- No retry and no record of runs.
- Pending work held only in memory, lost on restart.
- A sync that drops queued changes, or stops refreshing after the first full
  run.
- Deletions on the server that never reach the device.
- Polling that carries on while a live connection is open.

## To decide

- The queue for each stack.
- Where the schedule lives: in the app or in the platform.
