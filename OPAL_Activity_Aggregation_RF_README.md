# OPAL REFORGE - Activity + Aggregation Robot Framework automation (complete set)

**Status:** every suite passes the Robot Framework 7.5.1 dry-run (933 tests, 9 suites) and every keyword of the 6 libraries
(499) resolves uniquely. **Not yet run on the real application.**

## Folder content
* `md/...`      one `.md` per file (title, purpose, `Save as` path, full code)
* `source/...`  the same files, ready to copy / commit as they are

| file (Save as) | purpose | lines |
|---|---|---|
| `mesTests/pageObj/eng/activityCreationPage.py` | Locators of the Add Activity page - root matches Add AND Modify | 228 |
| `mesTests/pageObj/eng/activityUpdatePage.py` | Modify Activity page only: header, status toggle, global errors, messages | 51 |
| `mesTests/pageObj/eng/activityDetailsPage.py` | Activity details page: main block, panels, see-more dialog, side-nav tree | 159 |
| `mesTests/pageObj/eng/aggregationCreationPage.py` | Locators of the Add Aggregation page - root matches Add AND Modify | 153 |
| `mesTests/pageObj/eng/aggregationUpdatePage.py` | Modify Aggregation page only | 69 |
| `mesTests/pageObj/eng/aggregationDetailsPage.py` | Aggregation details page (+ person card suffixes shared with Activity) | 97 |
| `mesTests/maLibrairie/createActivityLibrairie.robot` | Primitives (scroll / hit-test / click), Add page keywords, tree, persons, DB, Create Activity | 1284 |
| `mesTests/maLibrairie/viewActivityLibrairie.robot` | Activity details readers + DB expectations (inheritance, geography, units, tree) | 1053 |
| `mesTests/maLibrairie/modifyActivityLibrairie.robot` | Activity Modify: apply changes, snapshots, expected DB, audit, cascade, fixtures | 966 |
| `mesTests/maLibrairie/createAggregationLibrairie.robot` | Add Aggregation keywords, DB, Create Aggregation | 901 |
| `mesTests/maLibrairie/viewAggregationLibrairie.robot` | Aggregation details readers, person cards, sessions (Login As Simple User), person fixtures | 572 |
| `mesTests/maLibrairie/modifyAggregationLibrairie.robot` | Aggregation Modify keywords, audit, fixtures | 623 |
| `mesTests/testCases/reforge/activityReferential/activity/ActivityCreation.robot` | Suite - Add Activity | 1869 |
| `mesTests/testCases/reforge/activityReferential/activity/ActivityModify.robot` | Suite - Modify Activity | 1353 |
| `mesTests/testCases/reforge/activityReferential/activity/ActivityHierarchy.robot` | Suite - hierarchy: level / path propagation, cycles, trees, inheritance | 554 |
| `mesTests/testCases/reforge/activityReferential/activity/ActivityDetails.robot` | Suite - Activity details (admin) | 641 |
| `mesTests/testCases/reforge/activityReferential/activity/ActivitySimpleUser.robot` | Suite - Activity as simple user | 273 |
| `mesTests/testCases/reforge/activityReferential/aggregation/AggregationCreation.robot` | Suite - Add Aggregation | 1926 |
| `mesTests/testCases/reforge/activityReferential/aggregation/AggregationModify.robot` | Suite - Modify Aggregation | 1387 |
| `mesTests/testCases/reforge/activityReferential/aggregation/AggregationDetails.robot` | Suite - Aggregation details (admin) | 558 |
| `mesTests/testCases/reforge/activityReferential/aggregation/AggregationSimpleUser.robot` | Suite - Aggregation as simple user | 212 |
| `utils/ReferentialDataGenerator_ActivityAdditions.py` | Methods to paste into YOUR ReferentialDataGenerator class | 72 |
| `utils/ReferentialDataGenerator_AggregationAdditions.py` | Methods to paste into YOUR ReferentialDataGenerator class | 67 |

## What you must provide (your existing files, not in this set)
| keyword | file |
|---|---|
| `Go To Home Page`, `Open Home Page with admin rights`, `Close all my browsers` | `maLibrairie/homePage.robot` |
| `Click Add Button`, `Sql Escape`, `Trigger Blur On` | `maLibrairie/referentialCommonLibrairie.robot` |
| `Execute Select Query`, `Execute Update Query` | `maLibrairie/connectDbFacade.robot` |
| the methods of the two `utils/..._Additions.py` | your `utils/ReferentialDataGenerator.py` class |

### Simple user - ONE place to edit
`viewAggregationLibrairie.robot` -> keyword **`Login As Simple User`**: replace its `Fail` line by your simple-user login keyword
(it must open the browser on the OPAL home page as a non-admin user). Both `*SimpleUser.robot` suites use it; no admin suite
switches session any more.

## Suites
| suite | tests | scope |
|---|---|---|
| ActivityCreation | 195 | Add Activity page |
| ActivityModify | 147 | Modify page: every field / mapping, status, Reset, runtime + backend validation, dropdown rules |
| ActivityHierarchy | 47 | parent change, level / path propagation, cycles, trees, inheritance propagation, cascade audit |
| ActivityDetails | 74 | details page as admin |
| ActivitySimpleUser | 33 | list / details / access as simple user |
| AggregationCreation | 199 | Add Aggregation page |
| AggregationModify | 148 | Modify Aggregation page |
| AggregationDetails | 67 | details page as admin |
| AggregationSimpleUser | 23 | list / details / access as simple user |

Run examples: `robot --variable language:eng -i smoke mesTests/testCases/reforge/activityReferential`,
`-i hierarchy`, `-i audit`, `-i simple_user`, `-e slow`, `-e needs_confirmation`.

## Hierarchy coverage (ActivityHierarchy.robot)
* L1 -> L2, L2 -> L1, same-level move (level kept, path changed), move under a sibling
* subtree moved deeper / up / a middle chain node moved to L1: every level re-computed, levels above unchanged
* path propagation: every descendant re-prefixed, the OLD prefix no longer used anywhere ; path = root + ancestors + itself
* move away and back restores the exact paths ; same parent / level 1 again = "no modification"
* cascade audit: ONE revision, revtype 1 for the moved activity AND each descendant holding the NEW level + path ;
  nothing outside the subtree touched (old parent, new parent, sibling) ; move + other field = one revision ;
  a move adds / removes no mapping row (persons, LEs, aggregation membership kept)
* refused: itself, a child, a grandchild as parent ; inactive activity never offered (Modify and Add tree), back once reactivated
* new child under a moved activity gets the new level ; Add-page tree shows the new path and badge
* inactive descendant moved with its parent then reactivated with a correct level
* deactivation after the only child moved away ; the new parent becomes non-deactivatable
* details: tree with recomputed badges, parent chip with the parent's new level, renamed parent, renamed activity on its aggregation
* inheritance: every new ancestor (grand-parent included) gains the subtree LEs, old ones lose them ; LE added / removed on a leaf
  reaches every ancestor ; shared LE stays once ; inactive leaf stops feeding its ancestors ; geography unchanged by a move
* deep tree (8 levels) with horizontal + vertical scroll ; tree search (no match, partial, case-insensitive) ; L11 colour = L1

## Reuse (no duplicated keyword)
* `createActivityLibrairie`: generic primitives (`Scroll And Click` with hit-test, `Scroll Until Hittable`, `Xpath Literal`,
  `Select Autocomplete Option`, DB helpers, `Create Activity`, `Create Activity Chain`) used by ALL libraries
* `viewAggregationLibrairie`: sessions (`Ensure Session As`, `Login As Simple User`), `Get Person Cards`, `Person Card Should Match`,
  person fixtures with automatic restore - used by the Activity libraries too
* Details fixtures live in the libraries (`Prepare Activity Details Fixtures`, `Prepare Aggregation Details Fixtures`) and are
  shared by the admin Details suites AND the SimpleUser suites
* Every `Evaluate` works on Python 3.8+ (no `$variable` inside a comprehension / lambda body)

## Switches (`--variable NAME:value`)
| variable | default | meaning |
|---|---|---|
| `GEO_INCLUDE_INHERITED` | False | countries also from inherited LEs |
| `INHERIT_ACTIVE_ONLY` | True | only ACTIVE descendants feed the inherited LEs |
| `INHERITED_EXCLUDES_DIRECT` | True | an LE both direct and inherited is shown as direct only |
| `LE_COUNTRY_COL` | businesscountry_id | LE column giving the country |
| `PERSON_MAIN_UNIT_SQL` | guess | person -> main unit SQL (`{ids}`); unit-vs-DB test skipped while it fails |

## To confirm on the real app (tests tagged `needs_confirmation`)
1. After a Modify submit the app lands on the details page.
2. Texts not yet seen live: no-modification, the 3 deactivation messages (matched on a token), "Legal entity is inactive", duplicates on Modify.
3. Activity details Persons badge (your screenshot: badge 4, 5 rows, paginator 7) - suite expects badge = rows = paginator total.
4. `PERSON_MAIN_UNIT_SQL` table / columns.
5. A move does not touch the old / new parent rows (no version bump, no audit row).
6. Inactive descendants re-pathed on a move ; inactive child hidden in the tree ; its LEs not inherited.
7. Simple user: update URL blocked, inactive records not displayed, inactive linked aggregations / activities not listed,
   Deputy section independent of the owner.
8. Level colour cycle (L11 = L1).
9. `*_aud` table / column names (Audit TC notes) ; revinfo.modifiedby filled for UI changes.

## Not automated yet (no DOM shared)
Activity / Aggregation list pages, advanced search filters, simple search, Export ALL.
