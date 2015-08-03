## Introduction and Motivation

The term _sequence_ refers to the list of datasets, instrument configurations and offset positions involved in collecting data for a Gemini observation.  Each individual dataset and its corresponding configuration is a single _sequence step_.  The sequence is represented internally by a software model.  We use the sequence model for many purposes in the Observatory Control System and in its client applications like the Observing Tool.  For example, we need the sequence model to calculate planned time, perform Phase 2 validation checks, and decide how to set up "smart" GCal Unit arc and flat calibrations.

Unfortunately the existing sequence model suffers from serious flaws which make it difficult to work with and maintain.  Model limitations have been holding back a number desireable features for more than a decade.  To get sense of what we mean by "flaws" there is no better example than the fragility issue that every Gemini observer knows well.  In particular, because the sequence is modeled internally as a collection of loops, once it has started executing it is difficult to change.  Even adding a few extra steps at the end to get better signal-to-noise can be challenging.  The reason is that any change to a loop produces additional steps which, had they been executed in order, should have happened before the last successfully executed step.  For example, consider a sequence configured roughly as a series of offset positions:

  * Offset (ABBA)
    * Observe 2X

When unrolled into a series of steps, that will produce 8 datasets: A, A, B, B, B, B, A, A.  Now assume that the first 3 datasets have been collected: A, A, B.  If we change the "Observe 2X" to "Observe 3X" we should then generate 12 datasets: A, A, A, B, B, B, B, B, B, A, A, A yet already the 3rd dataset we collected doesn't match the sequence (it is at position B instead of A).

![ABBA.png](seqModelGoals/ABBA.png)

This may not be a very realistic example but it should be easy to see how the existing representation is fragile.  Great pains were taken in the implemenation of Smart GCal for a similar reason -- the mapping of instrument configurations to required calibration configurations can change after the corresponding calibration steps have already been executed.  We therefore attempt to record executed calibration step configurations in an immutable list but the implementation has proven to be buggy.

The current sequence model is also slow because each time we need to know what the sequence will produce we much "unroll" the loops.  This is done repeatedly in the OT and is a contributing factor to the performance issues surrounding large programs.

In order to solve all of these issues and permit new features like combining aquisition and science sequences in a single observation, we need to change the way that sequences are modeled internally.  Specifically we plan to switch to a flattened list of sequence steps instead of a collection of nested loops.  This may sound like a trivial update but it will touch 15 years of code that have been built with the existing model.  There are a number of considerations to take into account, such as the impact on the size of the data sent between the OT and an ODB, how to handle synchronization conflicts, etc.

The purpose of this document isn't to cover the technical details of how the implementation will work but rather to look at the possibilities that will be unlocked by a new sequence model.  The idea is to ensure that everyone is aware of and in agreement with our vision for the changes that will be implemented over the coming years.  This is important because an upfront discussion can help guide technical decisions about how to represent the sequence and the types of operations the model must support.  For example if there is a feature that we feel is important to the end user that after discussion turns out to be misguided, it can save complications in the model that would have otherwise been needed.  This document contains initial thoughts about changes to the sequence model and the impact they could have on the UI.  The ideas are still pretty rough but our hope is that this will provide a starting point for discussing and refining the goals.

## Overview

Both in the program model and in its representation in the Observing Tool, we plan to _flatten_ the entire sequence hierarchy into a single node.  In particular, we will combine instrument, obslog, sequence, and at least part of the seqexec UI into a single "Sequence" node.  The Target and Conditions nodes would remain separate.  You can think about the individual sequences as sharing the same target and conditions.  Eventually we will allow multiple sequence nodes per observation (for example to combine acquisition and science sequences).  

![flattened.png](seqModelGoals/flattened.png)

Internally each sequence becomes a simple list of steps, so there is no need to generate it each time it is needed.  The UI will be a challenge, as is detailed in the next section. 

Allowing multiple sequences per observation is a fundamental change and a number of issues will need to be worked out to make it a reality.  For example,

  * Sequences would become schedulable entities in this model and would need to be referred to individually.
  * Dataset labels might need to be updated to take this into account.
  * This change will impact the seqexec and QPT obviously, etc. etc.

Still, there is great benefit to switching to a flattened model even _before_ we allow multiple sequences per observation. We believe the work can be split into a number of phases each of which could come with an accompanying release:

  1. Flat sequence model and basic sequence editing.  The OT will present a table view of the sequence, allowing individual steps to be edited independently.  It should be possible to insert new steps where needed and delete steps that are no longer desired.  We must provide controls to edit multiple steps simultaneously.  A corresponding nested-loop view editor should be provided as well for situations in which it is easier to envision the sequence that way.

  2. Combine obslog and sequence node.  The idea is to show executed steps in the same view as the editor for upcoming steps.  There should be no need to switch between different nodes in order to set the QA State or comment on datasets.

  3. Multiple sequences per observation.  There should be no limit to the number of sequences that an observation may have.  The most common use case for this is expected to be sharing target and conditions information for acquisition and science sequences.

  4. Seqexec controls.  Basic sequence execution should be possible directly in the OT, obviating the need to switch back and forth between an OT and a seqexec.

In the sections that follow, we will present UI ideas that assume all these changes are to be incorporated.  When we actually start to work on this project though, we would begin with just enough to flatten the sequence model and do basic sequence editing.  A release with just those changes could be made before moving on to later phases.

## Sequence Node UI

Roughly, a "Sequence" node could be divided into 3 areas representing the past, present, and future:

  * __Sequence Log__ - This is today's "Observing Log".  It is an immutable view of any steps that have already been completed along with controls for setting QA State and adding comments. The Sequence Log appears once you first slew to the target or in general whenever an event from the seqexec is received for that sequence. As datasets are executed, they are pulled up from the planning area below to become immutable entries (as far as the config is concerned) in the log. For each dataset it shows the label that is assigned, the FITS file name, the QA state, comment (if any) and then the config.  Here we could provide options for downloading datasets from the Gemini Science Archive as well for the convenience of PIs, even providing an option to automatically download datasets as they become available. 

  * __Sequence Execution__ - The current dataset being observed (if any).  Again this is an immutable view because it represents the dataset being observed at the moment.  Simple seqexec controls for pausing, aborting, resuming, etc. can eventually be incorporated as well.  Probably we should include a one-click mechanism to duplicate the dataset being executed into the top of the planning area below.

  * __Sequence Planning__ - This is where remaining steps are configured.  Since these steps have not been executed, there is no need to make them immutable, even after the sequence has been started.  (Until we have tight integration with the seqexec though, we will likely need to freeze editing until the sequence is paused or completed.  Otherwise we might allow a step to be edited that is currently under execution.)  Truly static values (like the MOS pre-imaging flag) should be presented differently somehow and not be editable once the sequence has started.  Whereas today Phase 2 checks are indicated at the root sequence node, we can place any warnings or errors directly in the corresponding steps.  As part of the eventual seqexec UI integration, "breakpoints" could be configured here as well in order to automatically pause the sequence when reached.

![combinedUI.png](seqModelGoals/combinedUI.png)

In this mockup, the first two datasets are part of the log of executed steps.  These are followed by the single dataset that is currently executing.  There is a yellow pause button to indicuate seqexec controls beside the current dataset.  For the first three datasets the configuration is shown in grey to indicate that it cannot be edited.  The "QA State" and "Comment" options would appear when you select an executed step, as shown in the figure.

Only steps in the planning section at the bottom (steps 4 and beyond in the picture)could be rearranged or edited.  The yellow triangle in the picture is meant to indicate that a breakpoint has been added at that step.  Note that the telescope offset and instrument configurations are shown as simple property sheets.  The idea is to present a uniform  interface rather than developing custom instrument layouts for each instrument.  Configuration that is shared across all steps is underlined, as is the case for the position angle and the MOS Pre-Imaging flag.

## Sequence Planning

Sequence Planning would have two views / editors.  A sequence table somewhat like the one we enjoy today and a loop hierarchy editor as well.  It should be possible to go back and forth between the two views.

### Sequence Table

The sequence table shows a row per dataset.  Columns appear for every parameter that differs across the sequence.  Parameters that never change are not shown in the table, but the user can see the values in the property sheet displayed for any selected dataset.

![propertySheet.png](seqModelGoals/propertySheet.png)

A major goal is to make arbitrary sequence editing possible.  The OT must support inserting and deleting rows at-will anywhere.  It should be possible to duplicate a row or rows, and to drag/drop to rearrange.

![popup.png](seqModelGoals/popup.png)

Multi-select rows and the editor shows the user values common across all selected steps and permits changes for all steps at once.

![multiSelect.png](seqModelGoals/multiSelect.png)

Phase 2 checking will be performed at all steps with any problems clearly indicated at the corresponding step.

![p2Check.png](seqModelGoals/p2Check.png)

### Sequence Loops

Initially creating a sequence or performing major edits may be easier to do with a nested-loop view like we have today.

![nestedLoop.png](seqModelGoals/nestedLoop.png)

It should be possible to map back and forth, though there will sometimes be multiple ways to arrange loops that generate the same sequence. For partially executed sequences, the loop structure might get a bit convoluted since the already executed steps would not be included.  Note this view is not stored anywhere and doesn't appear in the science program tree view. Rather, the user would switch between the table view and the nested loop view, which would be generated by analyzing any remaining steps.

### Smart GCAL

The UI doodles above deptict a "Night Baseline GCAL" row and show how that expands to two steps.  The expansion won't actually be stored in the model though, because it can change at any point in the future.  The OT simply reveals the mapping at the time the sequence is displayed.  Once a smart calibration is started, the notion of "smart" goes away and the current state of the expansion is kept as normal calibration sequence steps.  Similarly, if the user should edit a smart GCAL expansion (multi-step or not) it also loses its intelligence and becomes an ordinary manual calibration step.  With these changes to the model, it becomes possible to add support for smart darks which should work in a similar way.

## Random Implementation Notes

* Just like today's obslog node, the new Sequence node will feature a mix of values that are user-editable and values that should only be assigned in the server while executing the sequence.  An example of the later is the dataset file state (whether it has been found in the dataflow directory).

* I think the solution to keeping this reasonable will be to maintain two program nodes per Sequence (though the OT will show them as one node).  This is exactly the same thing we do for today's Observing Log node.

  * One node contains items edited only on the server.  This would be the seqexec events and data manager attributes (file state for example).

  * The other node contains the user-editable sequence, QA State, comments, etc.  In the UI itself, steps will move from the planning area up to the log area but this need not imply that the sequence itself be modified.  The UI will know which steps to show in the log because we'll have events for those and dataset file information.

* Special-case sync logic is a must.

  * Changes to the configuration of datasets that have already been executed or started will be ignored (?) in the sync.  The UI of course will not present the user with the option of editing observed step configuration but the sync should enforce this anyway.  For one thing, a user can edit a sequence offline and later find that it has already been executed.

  * We'll need a UI for resolving sync conflicts on a dataset-by-dataset basis.

* Just as for today's obslog node, we will have to poll for updates to the server-only sequence node.  Using the planned time information, we know how long each dataset is expected to take so that gives us a good clue about when we should be especially eager for an update from the server vs when we should be able to wait a bit longer.





