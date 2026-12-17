Knowledge Graph | Maintaining relationships

Publish once

1. Keep your current laws.csv and the Drupal iframe. This package uses the saved tracker with 179 laws. If you have made newer changes to relationships.csv or reference.json, merge them before publishing.
2. Extract this ZIP. Upload index.html, reference.json and relationships.csv beside laws.csv in the stn2 publishing folder. The README can stay on your computer. The updated page reads connections only from relationships.csv.
3. After publishing, search for EDCOM 2 or EDCOM II. Open RA 11899 and look for RA 12315 under Related laws. Follow the connection back. View details still uses the URL from laws.csv.

If your page already reads relationships.csv, the new CSV alone updates the pairs. The included reference.json adds the EDCOM search terms for both laws. The new index.html removes the old per-connection source links.

For future edits

1. Open the latest relationships.csv in Excel. Keep the header row. Each pair needs one row only. Both records must already exist in laws.csv.
2. Source law is the law making the change or citation. Target law is the law it changes or cites. For example, RA 12315 amends RA 11899. The graph shows the connection from both records.
3. Include the prefix RA, PD, EO or BP. When the same prefix and number identify multiple records, enter the tracker ID, for example ID 2571.
4. The other six columns are optional. For new entries, record the type and the source provision when known. Use References for a citation without a confirmed amendment or repeal. Do not add a pair just because the laws share a topic. Do not use the date of approval as a substitute for an unknown effective date. The full CSV is public.
5. Edit a row to correct a link or delete it to remove the link from both records. Save as CSV UTF-8 (Comma delimited) and upload only relationships.csv for a relationship change.
6. To preview locally, open index.html and select all three data files together. The page flags unmatched records, duplicate pairs and self-links. When a duplicate occurs, the first valid pair is kept.

Review of the 179-law snapshot

The first 25 rows preserve the previous pairs. Another 235 pairs were added from express references by number or name in the legislation. The file contains 37 amendments, 5 repeals, 4 partial repeals and 214 references. All 260 pairs matched the saved law records.

Direct means that the source text identifies the target law. This includes citations to earlier laws and provisions that preserve another law. Where a clause refers to inconsistent provisions, the row flags the need for review of its precise effect. The graph uses the general label Related laws. This screening does not establish current legal status or cover all Philippine legislation.

Possible additions to laws.csv

These connections are excluded until both laws have records. Confirm editorial scope before adding historical laws.

• RA 7686, Dual Training System Act of 1994. RA 11899 cites it in Section 7(j). RA 12063 expressly repeals it in Section 36. If you include the historical record, add both pairs.
• RA 12325, amendment of the Universal Access to Quality Tertiary Education Act. Add RA 12325 as the source and RA 10931 as the target if the new law is included.
• RA 11469, Bayanihan to Heal as One Act. RA 11494 cites it in Section 2. If included, enter RA 11494 as the source and RA 11469 as the target.

Items to check before adding links

• RA 11037, Section 4(c), gives a law number that conflicts with the name of the food fortification law. The unambiguous iodized salt reference in Section 4(d) is included. The potential link to RA 8976 is held for review.
• RA 11900 names the graphic health warnings law with a different number. Check the signed text before linking to RA 10643.
• RA 7277 has conflicting transcriptions for private education assistance. Check the signed text before choosing a target.
• The RA 11899 SitAn address in the saved tracker contains 12315 in its slug. Check the landing page title before changing the URL in laws.csv. The existing address has been preserved.
