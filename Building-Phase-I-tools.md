A typical Phase I release contains the following tools:

* PIT
* P1PdfMaker
* p1 schema

To build PIT for OSX, Windows, Linux32 and Linux64 do

    project app_pit
    ocsDistAll

Alternatively you can build each platform

    ocsDist MacOS

To build P1PdfMaker (Only on Linux) do

    project app_p1_pdfmaker
    ocsDistAll

For the p1-schema we make a tarball with the xsd files. Do:

    project bundle_edu_gemini_model_p1
    modelDist

The binaries are stored on the usual place

    app/pit/target/<version>/<platform>

## Version Numbers

This is a placeholder until someone with more information can provide detail.

* The version number has 3 digits and is edited in the top-level `build.sbt`. Like the OCS version number you set testing to "false" to make a production release.  Despite the 3rd digit in the version number, only the first two are respected in the application name (though they appear in the distribution files).  Therefore, the last digit should always be `0` (?)  For example, PIT production version `2016A.1.1` is specified with this entry:

````
pitVersion in ThisBuild := OcsVersion("2016A", false, 1, 1, 0)
````

* The version number creates a distinct XML schema version which is validated when adding skeletons and (probably) in ITAC as well.  (Here would be a good opportunity to make use of the 3rd digit -- one should be able to make a trivial label change to the PIT app, produce a distinct version for it, and yet not break skeleton imports.  Is there a meaning associated with the digits in the version number?  If so, we should document it here.)