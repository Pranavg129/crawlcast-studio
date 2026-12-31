CrawlCast Studio — Website Media Assets Folder
Crafted & Developed by Pranav Goyal

Place these files right here inside `commercial_launch/website/assets/`:

1. logo.png             (ALREADY GENERATED from your uploaded squircle icon — replace anytime)
2. demo_showcase.mp4    (Optional: your 40-second MNC showcase video for instant local autoplay loop)
                        Tip: If not present yet, index.html automatically falls back to your
                        embedded showcase film preview modal!
3. ui_studio.png        (Screenshot of Tab 1: Studio & Canvas / Broadcast Crawl Designer)
4. ui_datagrid.png      (Screenshot of Tab 2: Smart Data Grid & Excel Batching)
5. ui_dispatch.png      (Screenshot of Tab 4: Zero-Miss Drive & Gmail Dispatch Queue)

Recommended export sizes:
- demo_showcase.mp4: 1080p H.264 MP4 (faststart enabled, keep under 25 MB for crisp GitHub Pages loading)
- ui_*.png:          PNG at 1920x1080 or crisp laptop capture
- logo.png:          512x512 transparent or squircle PNG

SECURITY NOTE:
NEVER place `.py`, `.exe`, `.zip`, `.env`, `credentials.json`, `token.json`,
or `crawlcast_ledger.db` anywhere inside `commercial_launch/website/`.
