SitAn | Child rights knowledge graph

Regular updates

1. Edit laws.csv in Excel and save it as CSV UTF-8. You can also rename a fresh SitAn publications export to laws.csv. The graph accepts the original pipe-delimited export and standard comma-separated CSV.
2. Keep the column headings and existing record IDs. Put each law on one row. Use Philippine Laws in Report Type and a four-digit Release Year. Separate multiple values in Tag, Related sub-dimension and Related sectoral issue with a vertical bar (|). A blank Tag is fine.
3. Replace laws.csv in the same folder. Reload the graph after your host publishes the change. Check the law count, then search for a record you changed.

First setup

Extract the ZIP. Put index.html, laws.csv and reference.json together in the same web folder. Keep the page at its existing URL if you want your existing iframe link to keep working. The page loads both data files automatically over HTTP or HTTPS. No build step is needed.

To preview locally, open index.html and select both data files together in the file picker. Hold Ctrl on Windows or Command on Mac. Reload to test another CSV. The preview reads the files locally.

The graph displays only Philippine Laws. If you host the page publicly, use a laws-only CSV or make sure every row in the uploaded export is suitable for public download. The filter does not restrict access to the file.

When to edit reference.json

The SitAn export does not contain legal status or law-to-law relationships. These are kept separately and matched by record ID. New IDs default to “Not verified”. Removing a law hides any relationships involving that ID. Never reuse an old ID for a different law.

Update legalStatus and relationships when you have verified changes. The source and target are tracker IDs, not Republic Act numbers. Example relationship types include Amends, Repeals, Partially repeals and References.

Existing sub-dimensions can be reassigned to laws using the CSV. For a new sub-dimension, add its exact label and corresponding dimension under topicAreas in reference.json. New tags and cross-sectoral issues work directly from the CSV. Keep the six area entries in their current order.

Starting data

The package uses the Philippine Laws rows in publications-2026-12-16 (1).csv and the legal relationships, status information, search terms and provisional area mappings from the saved SitAn knowledge graph. There are 179 laws, 112 with tags, 409 topic and issue links, and 25 law-to-law links. These counts reflect the starting files. Review recommendations have not been applied. Legal status and external URLs have not been independently rechecked.
