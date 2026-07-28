# Late-Night Rides — Production Deployment

**Recommended Vercel project name:** `late-night-rides`  
**Deployment target:** Production  
**Framework preset:** Other  
**Build command:** Leave blank  
**Output directory:** Leave blank  
**Install command:** Leave blank  
**Root directory:** Project root

## Deploy from Vercel Dashboard

1. Sign in to Vercel.
2. Create a new project.
3. Use `late-night-rides` as the project name.
4. Upload this folder or import it from a Git repository.
5. Select **Other** for the framework preset.
6. Leave build and output settings blank.
7. Click **Deploy**.

## Deploy using Vercel CLI

```bash
npm install -g vercel
cd late-night-rides-production
vercel --prod
```

When prompted for the project name, enter:

```text
late-night-rides
```

This is a static, self-contained website. All artwork, author photography,
book covers, styling, and scripts are embedded in `index.html`.
