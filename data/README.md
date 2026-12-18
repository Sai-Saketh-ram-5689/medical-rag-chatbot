# data/

Put the PDFs you want the chatbot to answer from in this folder, then build the index:

```bash
python app/components/data_loader.py    # reads data/*.pdf, writes vectorstore/db_faiss
```

No documents are included. The original project used *The Gale Encyclopedia of Medicine* (second edition), a
commercial reference work that cannot be redistributed here; use a copy you are licensed to use, or other documents
you have the rights to, for example:

- Public-domain pages from [MedlinePlus](https://medlineplus.gov/). Some MedlinePlus content is copyrighted and
  licensed only for MedlinePlus, so check [its reuse rules](https://medlineplus.gov/about/using/usingcontent/) first.
- Openly licensed books from the [NCBI Bookshelf](https://www.ncbi.nlm.nih.gov/books/), within each book's license.

PDFs in this folder and the generated `vectorstore/` are ignored by Git.
