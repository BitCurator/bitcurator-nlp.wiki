The BitCurator NLP project is developing software for collecting institutions to extract, analyze, and produce reports on features of interest in text extracted from born-digital materials contained in collections. We are using open source natural language processing libraries to identify items likely to be relevant to preservation, information organization, and access activities. These may include entities (e.g. persons, places, and organizations), potential relationships among entities (e.g. those entities that appear together within documents or set of documents), and topic models to provide insight into how concepts are naturally clustered within the documents. We are developing software that will allow users to create customized reports from text discovered in disk images, providing both command-line executables and a public Python API to extend the capabilities of external tools.

## Rationale and Technical Foundation

Born digital collections often include a wide range of complex file formats (for example, Office documents, PDF files, email, and audiovisual materials) from which text may be extracted directly or by automated transcription. Text extraction from arbitrary collections of files is itself a non-trivial task; solving this problem is not a focus of the project. BitCurator NLP projects use existing software platforms including: 

* [textract](https://github.com/deanmalmgren/textract)
* [textacy](https://github.com/chartbeat-labs/textacy)
* [spaCy](https://spacy.io)
* [scikit-learn](//scikit-learn.org/stable/)
* [TextBlob](https://textblob.readthedocs.io/en/dev/)

to perform text extraction from heterogeneous collections of file and execute NLP tasks such as entity and entity relationship identification, topic modeling (and topic model visualization), and document summarization. The software will allow users to to perform text extraction from heterogeneous collections of file and execute NLP tasks such as entity and entity relationship identification, topic modeling (and topic model visualization), and document summarization. The software will allow users to pick candidate files from a collection and create human- and machine-readable reports (PDF or text, and JSON, respectively) that meaningfully characterize the contents of those files based on raw (unannotated) text that they contain.

## Generating Topic Models from Disk Image Contents

The [bitcurator-nlp-gentm](https://github.com/bitcurator/bitcurator-nlp-gentm) project simplifies the process of automatically analyzing disk image collections by text content, allowing archivists and other collecting institution professionals to identify potential topics of interest without requiring manual inspection of individual files or directories.

The software uses [//github.com/log2timeline/dfvfs dfVFS] to automate parsing and extracting file system contents from a wide range of disk image formats and file types. This toolset provides access to disk images stored as raw, EWF (EWF-E01, EWF-Ex01, EWF-S01), QCOW, VHD, and VMDK, and file systems including FAT, HFS, HFS+, NTFS, and ext2/3/4.

Once available file systems are exposed using dfVFS, text is extracted from candidate files using [textract](https://textract.readthedocs.io/en/stable/). The textract wrapper supports many different formats; the relevant formats can be targeted using a simple configuration file provided with bitcurator-nlp-gentm (for example, to reduct processing time by disregarding those files for which OCR would be required).

Extracted text is cleaned and processed using [pyLDAvis](https://github.com/bmabey/pyLDAvis) - a Python fork of the LDAVis tool described in [(Sievert and Shirley, 2014)](https://nlp.stanford.edu/events/illvi2014/papers/sievert-illvi2014.pdf) - to produce visualizations of topic models created from English language terms.

[[File:Bc-nlp-gentm-v1.png|350px|left]]
