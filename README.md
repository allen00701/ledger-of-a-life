# Ledger of a Life

A browser-based life simulation game. You're born into a random hand of circumstances — family tier, country, complexion, sex — and from there, every choice is yours: school, love, money, career, faith, health, family, legacy. Some moments are simple choices. Others are small game-theory matrices in disguise — a salary negotiation, a trust game with a partner, a promotion fight with a colleague — where your move meets a hidden disposition on the other side.

When the life ends, it generates a full **Game Theory Report**: whether you played more like a collaborator or a defector, how your decisions compared to the mathematically dominant strategy at every single stage, and how your outcome stacks up against 150 alternate lives simulated from the same starting hand — downloadable as a PDF.

**[Play it here](https://allen00701.github.io/ledger-of-a-life/)** ← replace this with your live GitHub Pages link once it's deployed (see below)

## What's inside

- A full life-simulation game engine (birth → death, ~25 scripted milestones + an elder loop), pure HTML/CSS/JS, no build tooling required to run it
- A Game Theory Report screen: collaborator/defector verdict, strategy-mix chart, life-trajectory chart, OLS regression insights, a 150-life Monte Carlo variance analysis, a decision tree, and a full ledger comparing your choice to the dominant strategy at every decision
- PDF export of the full report

## Repo structure

```
ledger-of-a-life/
├── src/
│   └── game.html        # the actual game — edit this
├── docs/
│   └── index.html        # built output — this is what GitHub Pages serves
├── build.py               # assembles docs/index.html from src/game.html
├── serve.py               # local preview server (build + serve on localhost)
├── requirements.txt
└── README.md
```

The game itself needs no dependencies — it's self-contained HTML/CSS/JS (Chart.js, html2canvas, and jsPDF load from a CDN at runtime for the report screen). `build.py` and `serve.py` use only the Python standard library.

## Local setup

```bash
git clone https://github.com/<your-username>/ledger-of-a-life.git
cd ledger-of-a-life

# Preview it locally — this builds docs/index.html and opens it in your browser
python3 serve.py
```

To just rebuild without serving:

```bash
python3 build.py
```

To rebuild automatically while you edit `src/game.html`:

```bash
python3 build.py --watch
```

## Deploying / hosting on GitHub Pages

This repo is set up so GitHub Pages serves straight out of the `docs/` folder — no server, no CI required, free hosting.

1. Make sure `docs/index.html` is built and committed (`python3 build.py`, then `git add docs/`)
2. Push to GitHub
3. On GitHub: **Settings → Pages**
4. Under **Build and deployment → Source**, choose **Deploy from a branch**
5. Branch: `main`, folder: `/docs` → **Save**
6. Wait ~1 minute, then your game is live at:
   `https://<your-username>.github.io/ledger-of-a-life/`

Update the "Play it here" link at the top of this README with that URL, then share that link on LinkedIn — anyone who clicks it lands straight in the game, no download or install needed.

Anytime you edit `src/game.html`, just re-run `python3 build.py`, commit `docs/index.html` again, and push — GitHub Pages picks up the change automatically within a minute or two.

## License

MIT — see [LICENSE](LICENSE).
