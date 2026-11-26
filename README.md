# AWS Student Builder Group · TUM Garching

Static club website based on V2. The site uses system fonts and has no build or package dependencies.

## Local preview

Open `index.html` in a browser, or run `python3 -m http.server 8000 --directory .` from the repository root and open <http://localhost:8000/>.

Edit event information, navigation, resources and FAQs in `index.html`.

## Branding

The blue AWS Student Builder Group primary brandmark in `brand-blue.svg` is the original artwork from the program creative kit. The favicon uses the kit's program icon geometry with the same `#42B4FF` fill. The other illustrations come from the V2 archive. The site uses the V2 charcoal, light, mint and purple palette with `#42B4FF` in place of orange accents. AWS artwork is used for club identification.

## Connect the existing Netlify project

1. The GitHub repository is [ilyeshassayoun/awssbg-tum](https://github.com/ilyeshassayoun/awssbg-tum). The production branch is `main`. To publish changes, commit them and push to that branch.
2. Open the [existing Netlify project](https://app.netlify.com/projects/admirable-fudge-f7158d/overview). In **Manage**, open search for **Repository**, then choose **Connect an existing repository**, select GitHub, and grant Netlify access to this repository if prompted.
3. Set the production branch to `main`, leave the base directory and build command blank, and use `.` (repository root) as the publish directory. The included `netlify.toml` sets the publish directory.
4. In **Deploys**, confirm that the version from the GitHub commit is published to production. If it appears as an unpublished version, open the version and select **Publish**. Open [the existing site](https://admirable-fudge-f7158d.netlify.app/) and verify the blue logo and accents. Use the existing project to retain its URL and access settings.

