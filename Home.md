# Definition of Done
GroupStrip's definition of done for: 

**Documentation Cards:**

The required documentation is completed and added to the Wiki.

**Development Cards:**

The required development code is tagged with a version number and deployed to the public DockerHub project page.
# Contribution 
- All commits should have a descriptive title. 
- All `PR`s should be associated with an `Issue`. 
- A single PR should ideally only contain one commit.
- `Issues` will automatically be moved across each column as they are picked up and closed.
- You must receive a review from an administrator prior to your PR being merged. 
- Merge is blocked for non-administrators.

# Deploy
- Always tag a new release with [semantic versioning](https://semver.org), i.e. `MAJOR.MINOR.PATCH`.
- Use GitHub Releases in order to manage tags & releases.

# Release Management
- GitHub Actions used to deploy to DockerHub.
- GitHub Actions used to run tests.
- A test failure will stop the deploy. 