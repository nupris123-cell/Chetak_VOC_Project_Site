# Chetak VOC project information site

A buildless GitHub Pages information website. The four HTML pages and shared stylesheet have no runtime dependencies. This checkout is for public-facing source review.

## Local preview

From this website repository, run:

```powershell
python -m http.server 8000 --bind 127.0.0.1
```

Open `http://127.0.0.1:8000/` and check Home, Demo, Privacy and Terms. Press Ctrl+C to stop. To reproduce the deployed subpath, copy only these site files into a folder named `Chetak_VOC_Project_Site` within an otherwise empty preview directory. Serve that preview directory on loopback and open `http://127.0.0.1:8000/Chetak_VOC_Project_Site/`.

## Publication after owner review

1. Review all four pages, including the approved public contact on the privacy and terms pages.
2. Review the exact files and commit them in this website repository. Verify the destination is the intended public repository, then push the reviewed `main` branch.
3. In the website repository’s **Settings → Pages**, choose **Deploy from a branch**, then select **main** and **/(root)**. The empty `.nojekyll` file keeps the site buildless.
4. After deployment, check the project URL, its four routes, and the active HTTPS certificate. The expected address is [Chetak VOC Project Site](https://nupris123-cell.github.io/Chetak_VOC_Project_Site/). It is the information website URL. Reviewer access to the private prototype remains a separate approval question.

[GitHub Pages publishing settings](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).
