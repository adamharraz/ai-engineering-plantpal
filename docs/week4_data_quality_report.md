# Individual Project Audit Form

## A. Project context

| Field | Response |
| --- | --- |
| Project title | PlantPal - AI Plant Identification and Personal Care Assistant |
| Project purpose | PlantPal helps beginner indoor-plant owners in Malaysia identify plants from photos and find care advice for them. |
| Application requirements | FR1 plans to use an external API to suggest plant names. I need labelled photos to check its suggestions. FR8 needs reviewed care passages and links to their sources. Missing guides can leave some questions unanswered. |
| Data sources and types | I used three English 54 Weng Thye Nursery guides (TXT) for care and three CC0 iNaturalist photos (JPEG to PNG) to check image preparation. They cover golden pothos, snake plant and spider plant. |
| Sample inspected | I checked all 19 prepared items from Week 3: 16 text chunks and three photos. This included repeated menu text and a wide shot of the spider plant. My findings apply to these items. |

## B. Data quality assessment

| Field | Response |
| --- | --- |
| Completeness | I saved the visible text from all three guides. The answers in expandable sections were left out, so some care questions may be missing details. |
| Consistency | All three photo labels matched my Week 3 records. I mapped the snake plant synonym to the name used in PlantPal so I can link the photo to the right guide. |
| Accuracy | All 16 chunks matched the saved guide text after I ignored spacing and case. I still need to check the advice against an independent reference and verify the photo labels. |
| Timeliness | I saved the guides on 17 November 2026. None showed a publication date, so I could not tell how current the advice was. I would recheck it before using it in PlantPal. |
| Uniqueness | All 16 IDs were different, but two groups of identical text appeared three times each. Repeated menu text could show up in place of useful care advice. |

## C. Two validation rules

| Field | Response |
| --- | --- |
| Rule 1 | I checked for empty chunks and chunks over 500 characters. Each chunk had to contain text and be 1 to 500 characters long. All 16 passed (37 to 500 characters). If one fails, I would check the original guide and fix the split before running the check again. |
| Rule 2 | I checked for damaged exports, changes in size and leftover metadata. Each photo had to open as an RGB PNG, keep its original dimensions and contain no embedded metadata. All three passed. If one fails, I would export it again from the original and recheck it. |

I would review failures before deleting anything. An export or split can be fixed and deleting it straight away could remove useful data.

## D. Coverage and potential bias

| Field | Response |
| --- | --- |
| Coverage findings | I used one photo per species to check image preparation. Week 3 did not test the identification API. One English nursery guide per species covers light and watering. Some less common care questions may need more sources. |
| Potential bias and its effect | One photo per species can hide API errors in dim light or at unusual angles. I cannot confirm a bias from this sample. I would compare the API's top three suggestions using independently labelled photos in different conditions. |

## E. Responsible data practices

I can trace the guides and photos using the source links, dates and hashes in my Week 3 [inventory](week3_data_inventory.md) and [manifests](../data/pipeline_v1/).

The sample has no PlantPal user records. The photo credits include public usernames. All three prepared photos had no EXIF or GPS metadata.

The photos are recorded as CC0. The guides are public to read, but I have not confirmed permission to reuse their text in public answers. I will keep the saved guides and chunks private and check permission before using them in public answers.

## F. Engineering decision

**GO WITH CONDITIONS**

### Evidence-based justification

I can keep building the internal prototype. All 16 chunks matched their sources and all three photos passed the export checks. I still need to test the API and confirm that the care advice is accurate and that I can use it in public answers.

### Two priority improvements

1. Remove repeated text and recover missing answers. Check the advice against an independent reference, confirm usage rights and test the answers against the reviewed guides.
2. Test the API with at least 10 independently labelled photos per species. Use different lighting, angles and growth stages and include lookalikes.

## Appendix - Supporting evidence

### Text validation output

| Plant | Result | Chunk length |
| --- | --- | --- |
| Golden pothos | Passed 5/5 | 37 to 496 characters |
| Snake plant | Passed 6/6 | 37 to 500 characters |
| Spider plant | Passed 5/5 | 37 to 466 characters |

| Check | Result |
| --- | --- |
| Total passed | 16/16 |
| Empty chunks | 0 |
| Over 500 characters | 0 |
| Source text matches | 16/16 |
| Source file hashes matched | 16/16 |
| Unique IDs | 16/16 |

Example of repeated menu text in records `money_plant-0004`, `snake_plant-0005`, `spider_plant-0004`.

### Photo validation output

| Plant | Result | Format | Dimensions | Metadata |
| --- | --- | --- | --- | --- |
| Golden pothos | PASS | RGB PNG | 1536 × 2048, unchanged | Metadata fields 0 |
| Snake plant | PASS | RGB PNG | 1152 × 2048, unchanged | Metadata fields 0 |
| Spider plant | PASS | RGB PNG | 1536 × 2048, unchanged | Metadata fields 0 |

**Total passed 3/3**

I rechecked the saved Week 3 files. The text export and all three PNGs matched the hashes Colab recorded.

The three original JPEGs were under FR1's 5 MB limit. Two prepared PNGs exceeded it. These PNGs were for internal checks. I still need to confirm what the identification API accepts.

![Week 3 Colab screenshot showing both preparation steps passed the repeatability check.](week4_colab_repeatability.jpg)
