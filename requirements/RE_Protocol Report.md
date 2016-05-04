
See: [Issue #11](https://github.com/christophpickl/gadsu/issues/11)

Single Protocol
============================================================

Its aim is to provide a _cheatsheet_ to prepare for the next treatment for a specific client. It contains client specific properties as well as summaries for all treatments so far.

Content
------------------------------------------------------------

* Basic properties
  * Contact data does not need to be included (be aware of data privacy! maybe just first name)
  * TCM Data needs to be shortened somehow... see CPropsComposer
* Picture (if available)
* Summary of each treatment
  * Title: Number displayed big
  * date right next to it
  * and duration
  * about client
  * about treatment
  * about homework
  * note


Multi Protocol
============================================================

Aka "sammelprotokoll"'s purpose is to be used for your Shiatsu school, as after each year one has to prove that a certain amount of work has been, due to legal obligation.

It is an extension of the **Single Protocol** but with multiple clients and additional pages.

Content
------------------------------------------------------------

* Cover Page
  * A nice front image
  * Big title stating its a "sammelprotokoll"
  * Date of generation
  * Author (customizable via preferences)
* Intro Page
* Protocol 1-n Pages

Persistence
------------------------------------------------------------

In order to figure out what treatments have been printed out already (as they might have been given to the school yet and we dont want to pass the same prtocol twice),
the generation of a report has to be persisted. This will lead to an exclusion for future multi protocols.

It is **NOT** required to be able to fully regenerate the report in its original state, as a common business receipt might be!

Protocol Wizard
============================================================

A common wizard which assists in generating a report.

* UI to define criteria
  * e.g.: Date range
  * only include not-yet printed treatments
* fine-grain select/deselect clients/treatments
* Actions: preview, save, print document
* (reprint old protocols? or maybe some simple management view to CRUD the persisted data)

* show progress dialog and run background swing worker
* save file validate proper save target

CPropsComposer
============================================================
This unit can compose a natural description (plain sentences) constructed based on the checked TCM fields.
