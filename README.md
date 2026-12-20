# DeskPro signaling server

The DeskPro signaling server, ready to host on [Render](https://render.com) for free.

| File | What it is |
|---|---|
| `signaling.js` | The whole server in one file, with no dependencies |
| `package.json` | Tells Render to run it with Node.js |
| `render.yaml` | Render settings (free plan, health check) |

Deploy: on Render, click **New → Blueprint**, then pick this repository.
When it's live, set DeskPro → Settings → Signaling server to `wss://<your-service>.onrender.com/ws`.

Full guide: `docs/RENDER-SETUP.md` in the DeskPro project.
