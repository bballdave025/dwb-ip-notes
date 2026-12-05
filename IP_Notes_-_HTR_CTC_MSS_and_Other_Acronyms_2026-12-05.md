# IP Notes — HTR, CTC, MSS, and Other Acronyms

**Author:** David BLACK (DWB, GitHub @bballdave025)  
**Date recorded:** 2026-12-05  
**Status:** Future project, idea stage  
**Classification:** A (primary) — Independent Research. B (secondary) — Personal ML Learning Experiments. [Classification framework](IP_Classification_Framework_rev2026-06-08.md)

## Research question

Can an existing scholarly edition of a manuscript (MS, plural MSS) supply reliable line-level training examples for handwritten text recognition (HTR) with connectionist temporal classification (CTC)? The question arose while examining the facing facsimile and diplomatic transcription of *The Book of Margery Kempe*, London, British Library, Add MS 61823. The proposed work is to pair each manuscript line with a transcription of the marks visible in that line and to preserve the editor’s interpretation alongside it. [Southeastern Louisiana University edition, Joel Fredell, editor](https://english.selu.edu/kempe/)

## First experiment when resumed

Start with folio 1r, transcription block `ab2`. Locate the corresponding line in the original facsimile, check both ends of the crop, and pair the crop with its diplomatic text. Record the shelfmark, folio and side, edition block ID, and image coordinates. In block `ab3`, the viewer encodes both the scribal form `co͒fort` and the expansion `comfort`. Use one target per experiment and keep both forms recoverable. Folio iv verso illustrates a different case: writing is visible but the viewer has no transcription. Mark it *unlabelled* and omit it from supervised training until transcribed. [Edition viewer](https://english.selu.edu/kempe/showcase/webapp.php) · [Project’s character conventions](https://english.selu.edu/kempe/special_characters/embedded.php)

## Provenance and leads

The edition describes its Add MS 61823 facsimile images, credited to the British Library Board, and Fredell’s transcripts as public domain. The viewer also displays a British Library Board copyright credit. Preserve both statements with the source record. The repository’s CC BY 4.0 licence applies to this note; retain each source’s own terms for its images and transcriptions. [Edition’s rights statement](https://english.selu.edu/kempe/legal.php)

Revisit **ARCA** for manuscript transcriptions, then **Gallica or a related BnF service**. I recall seeing a notice about using transcriptions and images for AI training. The provider, collection, and wording still need verification. Before adding an example, identify the paired image and transcript and save the applicable terms for each.

*End of document*
