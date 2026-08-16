CAFE WEBSITE - FINAL VERCEL FIX

ROOT FILE STRUCTURE
-------------------
Keep EVERY file directly in the repository root:

index.html
vercel.json
image-01.webp
image-02.png
image-03.webp
image-04.webp
image-05.webp
image-06.webp
image-07.webp
image-08.webp
image-09.webp
image-10.webp
image-11.webp
image-12.webp
image-13.webp
image-14.webp
image-15.webp
image-16.jpg

There is NO assets folder.

IMPORTANT VERCEL FIX
--------------------
The vercel.json in this package is intentionally minimal:
{}

Do NOT replace it with a builds/routes configuration.

The previous builds configuration could cause only index.html to be included
in the Vercel deployment, while the image files were left unavailable.

GITHUB
------
1. Extract this ZIP.
2. Upload ALL files inside it to the ROOT of your GitHub repository.
3. Commit the changes.
4. In Vercel, redeploy the latest commit.
5. If Vercel still shows an old deployment, use Redeploy on the newest commit.

DO NOT:
- put images in an assets folder
- rename image files
- upload only index.html
- keep the old vercel.json with builds/routes
