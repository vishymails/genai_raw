How the binary/rich sample files in this folder were generated
=================================================================

sample.docx  -- generated with python-docx (a short doc with a heading,
                a couple of paragraphs, and a bullet list).
sample.xlsx  -- generated with openpyxl (two sheets: "Incidents" with
                sample support-ticket-style rows, and "Summary").
sample.pptx  -- generated with python-pptx (a 3-slide deck: title slide,
                a bullets slide, a closing slide).
sample.pdf   -- generated with reportlab (a small 2-page text PDF).
sample.eml   -- hand-written plain-text email file (RFC 2822-ish headers
                + body), no library needed.

sample.txt / sample.csv / sample.json / sample.html / sample.md / sample.xml
             -- hand-written text files, one per format, small enough to
                read in full and see exactly what each loader extracts.

sample_data/mini_dir/       -- a tiny folder (2 .txt files + 1 .md file)
                                used to demonstrate DirectoryLoader.

sample_data/notion_export/  -- two markdown files named in Notion's real
                                export convention ("<Page Title> <32-char
                                hex id>.md"), used to demonstrate
                                NotionDirectoryLoader with zero credentials.

The GitLoader sample repo (07_productivity_tool_loaders.py) is created
separately, at runtime, under /tmp/sample_git_source_repo -- see the
_ensure_sample_git_repo() function in that script.

None of these files contain real customer/company data -- all names,
tickets, and content are fictional, created for demonstration purposes.
