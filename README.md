# Navy Separation Planner

A free web app that gives sailors leaving the Navy a personal checklist and a dated timeline.
Answer ten short questions and it works out which steps apply to you and when each one is due.

**[Open the planner](https://tnepalmer.github.io/navy-separation-planner/)** (no account or install needed)

![Home page showing a countdown, the next hard deadline and the tasks coming up](docs/home.png)

## Who it's for

Active-duty sailors who are separating at the end of their enlistment, retiring, being separated
involuntarily, or going through a medical board. Local contacts cover the submarine bases;
the checklist and dates work from any command.

## What it does

- **Checklist:** only the items that fit your situation, with due dates, documents to have ready,
  what to finish first, and a link to the source of each rule.
- **Key dates:** a timeline of deadlines you can add to your calendar.
- **Terminal leave calculator:** estimates your last working day from your leave balance.
- **Local help:** Fleet and Family Support Center and VA claims contacts for your base.
- **Reminders:** optional phone notifications 7 days before an item is due and on the day.
- **Works offline** and can be added to a phone's home screen.

<img src="docs/checklist-phone.png" alt="Checklist on a phone" width="300">

## Privacy

Your answers and notes are saved only in your own browser. If you turn on phone notifications,
your device's notification address, your time zone, and the titles and dates of the items you
chose go to a small reminder server. Turning notifications off deletes them. See
[worker/README.md](worker/README.md).

## Accuracy

This is not an official Navy product. Treat dates as planning targets and confirm them with your
Command Career Counselor, CPPA and a VA-accredited service officer. Items marked "common practice"
are widely recommended steps, not written rules. Found a mistake?
[Open an issue](https://github.com/tnepalmer/navy-separation-planner/issues/new).

## How it's built

Built with [Claude Code](https://claude.com/claude-code). The app is plain HTML, CSS and JavaScript
with no framework and no build step.

| Path | What it is |
|---|---|
| `index.html` | The whole app |
| `sw.js`, `manifest.webmanifest` | Offline support and home-screen install |
| `worker/` | Reminder server, a Cloudflare Worker |
| `watcher/` | Weekly GitHub Action that opens an issue when a source page or NAVADMIN changes |

### Run it locally

```sh
git clone https://github.com/tnepalmer/navy-separation-planner.git
cd navy-separation-planner
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

### Publish and update

GitHub Pages serves the `main` branch from the root folder. After changing `index.html`, also change
`VERSION` in `sw.js` so installed copies pick up the update.
