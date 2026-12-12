# Review cases

These examples are fictionalized. Each starts with a specific promise. Change that promise and the verdict may change too.

## A filter panel loses two controls

**Request.** “Use the job search filters on the employer's vacancies page.”

The page renders the shared component. It also passes `exclude={["salary", "remote"]}`. The component tests all pass. The author says those filters seemed less useful on an employer page.

**Review.** A candidate looking for remote roles can filter all jobs, then loses that option on the employer page. The employer restriction scopes the results. It says nothing about salary or remote work. Remove the exclusions and follow both filters through the query. If the endpoint cannot handle them, report that constraint and leave the product choice open.

**Ask elsewhere.** What was silently lost in a move, rename, migration, or redesign? Compare actions and results even when both screens use the same component.

## A seven-day queue becomes a deletion deadline

**Promise.** Devices keep their own history. A relay delivers each authorized command to the sender's devices and to eligible recipients. Each command has seven days to reach them.

On day eight a person deletes a message. The phone removes its copy. The relay cannot find the original delivery record and rejects the new command. The tablet keeps the message indefinitely.

**Review.** The lookup silently introduced a seven-day deletion limit. Give the new command its own delivery window. Each device can apply it if it still has the target. Check edits, reactions, and receipts for the same lookup.

**Keep the boundary.** The relay must still enforce who may send and receive the command. A recipient's key may have changed in transit. If the original row is the only evidence of authority or routing, removing the lookup alone would be unsafe. Identify the missing evidence. A service that owns the canonical record has a different contract.

## A cancelled export blocks the next export

**Promise.** A workspace can run one export at a time. Once the worker releases its slot, anyone in the workspace can start the next export. The activity page keeps each job for an hour.

Someone cancels an export. The worker releases its slot. Starting another export returns “busy” because the previous job still has a record. A patch shortens retention to five minutes.

**Review.** Try again one second later. The export still fails, and the activity page now loses its history early. Use the worker's existing slot reservation to enforce the one-export limit. Keep the promised history.

## An empty import blocks a saved report

**Promise.** On first use, the dashboard shows a loading indicator until the first import finishes. A returning user can open a saved report offline.

An import finishes successfully with zero rows. The user reopens the dashboard offline. It interprets `rows.length === 0` as “initial import incomplete” and blocks the saved report. After a timeout, Retry fetches the account profile.

**Review.** Read the recorded import status to decide when loading has finished. The first run keeps its indicator and a returning user can open the report with zero rows. Trace Retry to the operation that actually failed.

## A local action waits for a server clock

**Promise.** Viewing missed calls on this phone clears its badge, including offline.

The phone records a missed call. The badge counts it, but the code that advances the “seen” cutoff skips calls without a server timestamp. The person opens the list and the badge stays lit.

**Review.** Compare which calls each side counts. Use the same local evidence for a device-local decision. Check that a later sync of the same call cannot make it new again. If cross-device ordering is a requirement, identify that separately before proposing a clock or a new ID store.

## A preview and a send disagree

**Promise.** Selecting a photo freezes a copy until the person deselects it.

Select a photo, crop the original in the system gallery, and return. The checked grid tile shows the crop. Quick Send transmits the earlier copy, including the edge the person thought was gone. Full-screen preview happens to be correct.

**Review.** Follow the tile and the outgoing file to their respective sources. Use the existing selected copy for both. After deselection, check the instant before the gallery returns the new image. A tap on an old frame must not silently select a different picture. Watching the entire library would add work without resolving which version the user chose.

## A fix leaves a second veto

**Claim.** “After a restart we try to read the file even if the OS never promised permanent access.”

Recovery now opens the file. The device runs out of space during copying. The Retry button still requires permanent access, and cleanup cancels the album item when Retry is unavailable. The person frees space while the original is still readable.

**Review.** Close the startup finding. Report the retry decision separately. If the contract allows retry on temporary failures, let the user attempt the read. Keep handling for an actual denial. If the contract explicitly requires a permanent grant, flag the policy tradeoff and explain who it affects.

## A wait survives the work it waited for

**Change.** Every photo now has to finish its preview before the draft can submit the album.

Two queues and a callback still wait for late previews. The upload worker also builds a second preview from the same unmodified JPEG.

**Review.** Find every producer and consumer, including restored jobs. Can a valid submission still lack a preview? Does the exported file differ in pixels, orientation, or format? If no path needs the wait, remove it. Reuse the equivalent preview. Preserve rollback when saving the message fails. A transcoded video may still need a frame from the actual output.

## A report and its CSV disagree about one invoice

**Promise.** The CSV contains the same invoices as the on-screen report for the same account and filters. Only approved invoices qualify.

The report query uses `status == approved`. The CSV writer uses `status != draft`. Both looked right when the only states were draft and approved. An invoice is now voided. It disappears from the report and still turns up in the export.

**Review.** Both paths answer “Which invoices qualify?” Route the CSV through the report's existing filtered query. Check a voided invoice on both paths. The download still needs its own permission check because someone can request the CSV directly.

**When to close the finding.** Suppose both paths already use that query. The UI also hides the download button for accounts without export permission, and the endpoint enforces the permission on every request. Those two checks each have a job. Leave them in place.
