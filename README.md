# Flask App on Vercel

[How to deploy a Python/Flask App to Vercel - DEV Community](https://dev.to/andrewbaisden/how-to-deploy-a-python-flask-app-to-vercel-2o5k)

```cmd
npm i -g vercel
mkdir vercel-python-app
cd vercel-python-app
python3 -m venv .venv
.venv/bin/activate
pip install Flask
set FLASK_APP=index.py
set FLASK_ENV=development
flask run
```

[Test Page](http://127.0.0.1:5000/)

For Deploy to Vercel:

- Add vercel.json
- Add requirements.txt

[Step-by-Step Guide to Deploying a Project to Vercel using GitHub Actions for Free - DEV Community](https://dev.to/tobidelly/step-by-step-guide-to-deploying-a-project-to-vercel-using-github-actions-for-free-l61)

- Publish to GitHub
- [Vercel](https://vercel.com/christorngs-projects) - Add New.. - Project
- vercel-python-app - Import Project
- Framework Preset: Other
- Deploy
- Continue to Dashboard
- [Test Page](https://vercel-python-app-sepia.vercel.app/)

## License

The original software and documentation authored for this repository are licensed under the [MIT License](LICENSE). Third-party code, dependencies, models, datasets, taxonomic data, images, media, tutorial materials, and other content retain their own licenses and are not relicensed by this notice. User content, private records, credentials and personal data are not included in this license grant. Linked and adapted tutorial material remains subject to its own original terms.
