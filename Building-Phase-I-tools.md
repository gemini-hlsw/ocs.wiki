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

