### Release.ymal execution steps explained

#### In nutshell the main steps include, 

* Checkout the code
* Scan the repo for SBOM
* Using the scanned details generate the provenance document
* Compile and package the code into jar
* Place the provenance document inside 'target' directory where jar file also resides
* Create file with git diff details and place inside the target directory.
* Zip the content inside the jar
* Create release
* Upload release


#### Each step explained in brief, 

Checkout the code
* With the help of checkout action the FastJson repository is cloned. 

Scan the repo for SBOM
* Using, `anchore/sbom-action` scan the files
* generate report with name, fastjson-Anchore-Scan.spdx.json which will be used in the upcoming job/task

Using the scanned details generate the provenance document
* Using, `philips-labs/slsa-provenance-action` prepare provenance document from the output of sbom scan.
* This job will return a file named, provenance.json
* This Action is compatible with SLSA level 1

Compile and package the code into jar
* Compile the source code and package it into jar file under 'target' directory
* There is an additional code checkout will happen prior to this activity as this is a separate job. 

Place the provenance document inside 'target' directory where jar file also resides
* Place the  provenance.json to 'target' directory

Create file with git diff details and place inside the target directory.
* using the `git diff` command prepare a diff of two tag - 1.2.24, v1.2.24-BeSp0.1
* Redirect and write the content to text file 
* Place the file under 'target' directory 

Zip the content inside the 'target' directory
*  Zip the 'target' directory.

Create release
* Using, `actions/create-release` prepare a release for the current release activity.
*  Prepare the release for the new tag.

Publish release 
* This activity is done with the help of,` StuYarrow/publish-release`
* Publish the release link in the github main page of the repo.

```