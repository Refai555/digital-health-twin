# Free Deployment Guide

The assignment requires a live, fully functional deployment. A practical free setup is:

- Backend API: Render free web service
- Flutter web app: Netlify free site

The backend must be deployed first because the Flutter web build needs the public API URL.

## 1. Deploy the Backend on Render

1. Push this project to a GitHub repository.
2. Open Render and create a new Web Service.
3. Connect the GitHub repository.
4. Use these settings:
   - Runtime: Docker
   - Root directory: leave empty if using `render.yaml`, or use `backend/DigitalHealthTwin.Api`
   - Dockerfile path: `backend/DigitalHealthTwin.Api/Dockerfile`
   - Plan: Free
5. Deploy the service.
6. Open the Render URL. The API home route should return:

```json
{
  "name": "Digital Health Twin Mental Health API",
  "status": "running"
}
```

Example backend URL:

```text
https://digital-health-twin-api.onrender.com
```

## 2. Deploy the Flutter Web App on Netlify

1. Open Netlify and create a new site from the same GitHub repository.
2. Netlify reads `netlify.toml` automatically.
3. Add this environment variable in Netlify:

```text
API_BASE_URL=https://YOUR_RENDER_BACKEND_URL
```

4. Deploy the site.

Example app URL:

```text
https://digital-health-twin.netlify.app
```

## 3. Live Review Checklist

Use the Netlify app URL for review.

- Open the app link.
- Save a mood entry from the Input tab.
- Confirm the success message appears.
- Open History and confirm the entry appears.
- Add three negative entries with high stress and low sleep.
- Open Insights and refresh.
- Confirm warning messages are displayed.

## Notes

- Render free services may sleep when inactive. The first request can take a short time to wake up.
- The current prototype stores data in memory, so mood history resets when the Render service restarts.
- The live app remains functional after wake-up, but stored demo data may need to be re-entered.
