**CICE Release Process**

* Determine type of release
  * new branch, new tag
  * merge master to branch, new tag
  * update to branch, new tag
  * Specify test strategy
* Create release project at https://github.com/CICE-Consortium/CICE/projects and create list of release tasks (see template below)
  * code changes
  * Update documentation including doc/source/intro/major_updates.rst
  * Update version via cice.setup --setvers and commit/push (Note that this will automatically change the documentation versioning. No manual changes are necessary.)
  * Push changes to master
  * Test
  * Create release notes at https://github.com/CICE-Consortium/CICE/wiki/CICE-Recent-changes
  * Generate and check html and pdf documentation via readthedocs
* Create release branch in repository if needed.  Naming convention is CICEm.n
  * Clone, branch, and push directly to the consortium repository
* Git Tag the release. Naming convention is CICEm.n.p
  * Tag and push directly to the consortium repository, use annotated tag (ie. git tag -a CICE6.0.0 -m "CICE6.0.0 tag")
* Verify tag/release page generation (should be automatic), https://github.com/CICE-Consortium/CICE/releases
  * Edit the release page to add additional info
* Create release specific tables on wiki, https://github.com/CICE-Consortium/CICE/wiki/CICE-Version-Index
  * Link release page and repo in table
  * Generate static documentation at readthedocs and link to release table (activate the tag under readthedocs "versions", may need to trigger a build of the master docs for the tag to appear), html and pdf.
  * Create DOI on zenodo and link in table
* Move release notes from https://github.com/CICE-Consortium/CICE/wiki/CICE-Recent-changes to https://github.com/CICE-Consortium/CICE/releases.  Include a listing of recent system configurations used for testing, such as compiler versions, etc.
* Move/generate release test results and post on test wiki.
* Post science results as needed
* Send out release email 

-----------------------------------------
**Template for CICE release**    (Icepack will be similar - edit this page to copy)

- [ ] Complete [tasks for release](https://github.com/CICE-Consortium/Icepack/projects/2)
- [ ] Create release notes at https://github.com/CICE-Consortium/CICE/wiki/CICE-Recent-changes
- [ ] Update version/release by running "cice.setup --setvers 6.0.2" and commit/PR modifications
- [ ] Review Copyright
- [ ] Generate and check html and pdf documentation
- [ ] Commit and push final changes to master including, making sure version update is included
- [ ] Create release branch in repository if needed
Naming convention is CICEm.n
- [ ] Generate test results and post to Test-Results wiki, use --bgen with release name if possible
- [ ] Git Tag the release
Naming convention is CICEm.n.p
This generates documentation at readthedocs
- [ ] Move release notes from https://github.com/CICE-Consortium/CICE/wiki/CICE-Recent-changes to https://github.com/CICE-Consortium/CICE/releases, and publish
- [ ] Add to zenodo community
- [ ] Add links in appropriate places on github where to find the release and tar file
[News](https://github.com/CICE-Consortium/About-Us/wiki/Consortium-News-and-Highlights)
[Version index](https://github.com/CICE-Consortium/CICE/wiki/CICE-Version-Index)
- [ ] Post science results as needed
- [ ] Send out release email s

-----------------------------------------
**Template for CICE incremental release** 

- [ ] Update version/release by running "cice.setup --setvers 6.0.2" and commit/PR modifications
- [ ] Review Copyright
- [ ] Create release notes at https://github.com/CICE-Consortium/CICE/wiki/CICE-Recent-changes
- [ ] Test, use --bgen with version name if possible and review tests
- [ ] Verify that html and pdf documentation is generated OK
- [ ] Move to release branch if needed and git tag the release. Naming convention is CICEm.n.p. This generates documentation at readthedocs
- [ ] Move release notes from https://github.com/CICE-Consortium/CICE/wiki/CICE-Recent-changes to https://github.com/CICE-Consortium/CICE/releases, and publish
- [ ] Add to zenodo community
- [ ] Verify readthedocs tags documentation is generated
- [ ] Post to Test-Results wiki
- [ ] Add links in appropriate places on github where to find the release and tar file
[News](https://github.com/CICE-Consortium/About-Us/wiki/Consortium-News-and-Highlights)
[Version index](https://github.com/CICE-Consortium/CICE/wiki/CICE-Version-Index)
- [ ] Send out release email s if needed

-----------------------------------------
**Template for zenodo software record** 

When a release is tagged, GitHub sends the information to zenodo, which assigns a DOI and creates a draft page for the release.  The draft must be edited for correctness.  The record will not appear on the CICE-Consortium community page until it has been edited. To find it, log in to [zenodo.org](https://zenodo.org) and click on 'Upload'. 

> Another method is to Edit the previous release on Zenodo, deleting the previous file and uploading a new one (which creates a new DOI), and then update the entries as needed.

Template:

- [ ] Filename(s) should already be populated
- [ ] Communities:  Add CICE-Consortium
- [ ] Upload type should already be Software
- [ ] DOI number should already be assigned
- [ ] Publication date listed will be the date of the GitHub tag
- [ ] Title will be the title assigned to the tag
- [ ] Authors:
1st author Consortium Lead, remaining authors in alphabetical order.
All people assigned to work on Consortium issues and code since the last release are Authors.  Look at prior release for a starting list, and check PRs or Contributors under the Settings tab to find new additions.
- [ ] Affiliations (cut and paste):
* Los Alamos National Laboratory
* Naval Research Laboratory Stennis Space Center
* National Center for Atmospheric Research
* Environment and Climate Change Canada
* Danish Meteorological Institute
* National Oceanographic and Atmospheric Administration
* Geophysical Fluid Dynamics Laboratory
* Institute of Oceanology, Polish Academy of Sciences
- [ ] Edit description as needed
- [ ] Edit version number
- [ ] Language:  English
- [ ] Keywords:  sea ice model, Icepack, CICE (as appropriate)
- [ ] Access right:  Open Access
- [ ] License:  Other (Open)
- [ ] Save and Publish

-----------------------------------------
**Template for zenodo dataset record** 

When a new forcing dataset is created, we need to upload it manually to zenodo, which assigns a DOI.  To upload a dataset, log in to [zenodo.org](https://zenodo.org) and click on 'Upload'. 

> If a dataset is being modified, you can Edit the previous version on Zenodo or create a new version if an entirely new file needs to be uploaded.

Template:

- [ ] Files:  Need to drag and drop the file here and then click "Start upload" green button in the upper right corner. Maximum size is 50GB.
- [ ] Communities:  Add CICE-Consortium
- [ ] Upload type should be Dataset
- [ ] DOI number will be assigned
- [ ] Publication date should match the date string on the file being uploaded.
- [ ] Title will be descriptive followed by - YYYY.MM.DD that matches the date string on the file being uploaded (e.g. "Icepack Forcing Data - 2020.03.26").
- [ ] Authors: CICE-Consortium
- [ ] Affiliation: CICE-Consortium
- [ ] Edit description with following text from the README.txt file: This file contains the near surface data required for testing Icepack at a single point. The latest information about CICE or Icepack forcing data and files can be found at the GitHub Resource Index: https://github.com/CICE-Consortium/About-Us/wiki/Resource-Index under the "Input Data" link. These data are provided by the CICE Consortium (https://github.com/CICE-Consortium).
- [ ] Edit version number: YYYY.MM.DD to match the date string on the file being uploaded.
- [ ] Language:  English
- [ ] Keywords:  sea ice model, Icepack, CICE (as appropriate)
- [ ] Access right:  Open Access
- [ ] License:  "Creative Commons Attribution 4.0 International"
- [ ] Save and Publish

