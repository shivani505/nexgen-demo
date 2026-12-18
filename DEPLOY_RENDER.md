# NexGen demo: Render + LiveKit Cloud (simple steps)

## 1. LiveKit Cloud (live class server)
1. Sign up at livekit.io and create a project.
2. Settings > Keys: copy **WebSocket URL** (`wss://xxxx.livekit.cloud`), **API Key**, **API Secret**.

## 2. Put the project on GitHub
- Upload the project folder to a **private** GitHub repo.
- DO NOT upload `.env` (it is already in `.gitignore`) and no need for `livekit/livekit-server.exe`.
- `recordings/nexgen-sample-class.mp4` must be in the repo (it is the sample recording).

## 3. Render
1. Render > New > **Blueprint** > pick your repo (it reads `render.yaml`).
2. When asked, paste `LIVEKIT_URL`, `LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET` from step 1.
3. Wait for the build. Open the Render link (it is HTTPS, so camera and mic work).

## 4. Test before you send the link
- Open `/login`, choose Admin: user and password are already filled. Click Sign In.
- Click **Start Demo Class** and allow camera + mic.
- Open the link in another browser, log in as Student > Sessions > Join.
- Recordings page: "Sample Class: Welcome to NexGen" plays immediately.

## Notes
- Free Render sleeps after ~15 min idle: open the link once yourself a minute before the client does.
- Free Render database may expire after some days: check Render's current free-plan rules before the demo.
- Recordings made in live classes are stored on Render's disk and disappear on redeploy (fine for a demo). The sample recording stays because it is in the repo.
- Use Chrome or Edge. Keep the host tab open while recording.
