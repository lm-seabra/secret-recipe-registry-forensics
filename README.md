# Secret Recipe: Registry Forensics Investigation

A Windows registry forensics investigation of an insider-threat case, written up as a project page.
Final project for the Ironhack Cybersecurity bootcamp, based on the TryHackMe room
[Secret Recipe](https://tryhackme.com/room/registry4n6).

**What it covers**

- The case: a trusted IT employee, a secret recipe, and a disk that showed nothing
- Method: four investigation phases across six registry hives, using Registry Explorer
- Findings with screenshots, a full answer table and a reconstructed timeline
- Analysis: MITRE ATT&CK mapping, detection opportunities and limitations
- Recommendations for GRC controls and cryptography

## Publish it with GitHub Pages

1. Create a new public repository on GitHub, for example `secret-recipe-registry-forensics`.
2. Upload the contents of this folder (`index.html`, `assets/`, `.nojekyll`, `README.md`) to the repository root.
3. In the repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select the `main` branch and the `/ (root)` folder, then save.
4. After a minute or two the site is live at `https://<your-username>.github.io/secret-recipe-registry-forensics/`.

## Structure

```
index.html          the page
assets/style.css    styles
assets/img/         screenshots (Figures 1 to 10)
.nojekyll           tells GitHub Pages to serve the files as they are
```

## Notes

- The scenario is fictional and comes from a training lab. The findings demonstrate method, not a real case.
- Registry evidence shows activity on a machine. It does not show who was at the keyboard or whether data left the network.
