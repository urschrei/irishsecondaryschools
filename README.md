# Irish schools

Open datasets of the primary and post-primary schools aided by the Department of Education, with locations, enrolment history, area deprivation and access measures.

The current data is for the 2025/26 school year: 3,216 primary schools, of which 149 are special schools, and 721 post-primary schools.

## Files

| File | Contents |
| --- | --- |
| `data/primary_schools.geojson` | Point data for primary schools in the 2025/26 school year. |
| `data/primary_schools.parquet` | data as GeoParquet. |
| `data/primary_enrolment.parquet` | Enrolment for each primary school and year, 2011/12 to 2025/26. |
| `data/post_primary_schools.geojson` | Point data for post-primary schools in the 2025/26 school year. |
| `data/post_primary_schools.parquet` | data as GeoParquet. |
| `data/post_primary_enrolment.parquet` | Enrolment for each post-primary school and year, 2011/12 to 2025/26. |
| `data/primary_name_review.parquet`, `data/post_primary_name_review.parquet` | Possible errors in the current school names. See [School names](#school-names). |
| `irish_secondary_schools_geocoded_2022.geojson` | The 2021/22 post-primary dataset from 2022. Not updated. |

`roll_number` is the Department's unique identifier for a school, which can be used to join the files to each other and to other Department datasets.

## Map viewer

The `site/` directory holds a map of the schools. It searches by name, address, roll number or Eircode, filters by the attributes of a school, lists the schools near a place, and compares up to four schools. For each school it shows enrolment since 2011/12, distances to other schools, and the deprivation score of the area. It can download the schools that match a search or filters as GeoJSON.

The workflow in `.github/workflows/pages.yml` publishes the viewer to GitHub Pages when `main` changes. The base map is from OpenFreeMap, with data from OpenStreetMap contributors.

## Columns in the school files

### From the Department of Education lists

| Column | Level | Description |
| --- | --- | --- |
| `roll_number` | Both | Department roll number, for example `60010P`. |
| `academic_year` | Both | First calendar year of the school year. `2025` is 2025/26. |
| `name` | Both | School name. The Department name with a standard capitalisation and spelling: see [School names](#school-names). |
| `address_1` to `address_4` | Both | Postal address. |
| `eircode` | Both | Eircode. |
| `phone` | Both | School telephone number in E.164 form, for example `+35318411594`. Where a school has more than one number, they are separated by `;`. |
| `county`, `local_authority` | Both | County and local authority. |
| `planning_area` | Both | Department school planning area. |
| `special_school` | Primary | `true` for schools on the Department's list of special schools. |
| `school_type` | Both | Primary: Ordinary, or Ordinary with Special Classes. Empty for special schools. Post-primary: Secondary, Vocational, Community or Comprehensive. |
| `school_level` | Primary | All Through, Junior or Senior. Empty for special schools. |
| `ethos`, `patron` | Both | Ethos and patron body. |
| `gender` | Post-primary | Boys, Girls or Mixed. |
| `attendance_type` | Post-primary | Day, Boarding or Mixed. |
| `irish_classification` | Both | Use of Irish as a teaching language. |
| `fee_paying` | Post-primary | `true` or `false`. |
| `deis`, `gaeltacht`, `island` | Both | `true` or `false`. |
| `female`, `male`, `total` | Both | Enrolment on 30 September. |
| `junior_infants`, `senior_infants`, `class_1` to `class_6` | Primary | Enrolment by class. Mainstream schools only. |
| `jc1`, `jc2`, `jc3`, `ty`, `lc1`, `lc2` | Post-primary | Enrolment by year group: Junior Cycle years 1 to 3, Transition Year, Leaving Certificate years 1 and 2. `lc2` includes repeat students. |
| `latitude`, `longitude` | Both | Location given by the Department, WGS 84. |

### Added by this project

| Column | Description |
| --- | --- |
| `for_review` | `true` if the name review file has a possible error in `name`. See [School names](#school-names). |
| `total_5y_earlier` | `total` five school years earlier. Empty if the school was not listed then. |
| `change_5y_pct` | Percentage change from `total_5y_earlier` to `total`. |
| `small_area` | 2022 CSO Small Area that contains the school. |
| `urban_area` | CSO urban area of that Small Area. Empty for rural Small Areas. |
| `ed_id`, `ed_name` | 2022 Electoral Division (ED) of that Small Area. |
| `hp_relative_index` | Pobal HP Deprivation Index 2022, relative score, for the ED. Lower scores show more deprivation. |
| `hp_absolute_index` | Pobal HP Deprivation Index 2022, absolute score, for the ED. |
| `hp_category` | Pobal label for the relative score. The 2022 ED values run from "Extremely Disadvantaged" to "Affluent". |
| `nearest_school` | `roll_number` of the nearest other school at the same level. For primary schools, only mainstream schools count. |
| `nearest_school_km` | Great-circle distance to that school, in kilometres. |
| `schools_within_5km` | Number of other schools at the same level within a great-circle distance of 5 km. For primary schools, only mainstream schools count. |

## School names

The build changes the Department names in two ways:

1. It converts names in capital letters to mixed case, for example `S N NA NGAEL` to `S N na nGael`. In names that the Department gives in mixed case, only `Agus`, `An`, `And`, `Na`, `Of` and `The` change, to lower case after the first word. The build also removes a comma at the end of a name.
2. It applies the tables in `spellings.toml`:
   - `[words]` gives the correct spelling of words that the Department lists often give without accents or apostrophes, for example `Padraig` to `Pádraig` and `Marys` to `Mary's`, and the full form of some abbreviations, for example `Mxd` to `Mixed`.
   - `[phrases]` gives the correct form of groups of words, for words that are correct alone but not together, for example `Special Sc` to `Special School`. `Sc` alone can be `Scoil` or `School`.
   - `[suspects]` lists words that are possibly spelled incorrectly, with a possible correct spelling, for example `Mor` and `Mór`. Some words have more than one possible spelling: `Rath` can be correct, or can be `Ráth`. The build does not change these words.
   - `[schools]` gives the correct name of a single school, by roll number. It replaces the name in each year that the school has its current name.

The build then examines each current name for possible errors that remain, and writes them to the name review files. A school that has one or more possible errors has `for_review` set to `true`. The build does not examine the names of schools in `[schools]`.

| Column | Description |
| --- | --- |
| `roll_number`, `name` | As in the school files. |
| `kind` | The kind of possible error. See the table below. |
| `text` | The part of `name` that has the possible error. |
| `suggestion` | A possible correction of `text`. Empty if there is no suggestion. |

| `kind` | Possible error |
| --- | --- |
| `spelling` | A word in `[suspects]`. |
| `typo` | A word that occurs in one name only and that is one letter from a word that occurs in five or more names, for example `Eucate` and `Educate`. |
| `apostrophe` | A word after `St` or `Saint` that ends in `s` and that occurs elsewhere without the `s`, for example `Cronans`. |
| `capitals` | A word in capital letters, a word in lower case that is usually capitalised, or a short word such as `of` or `na` that is capitalised after the first word. |
| `abbreviation` | A shortened word, for example `Mxd` or `Nfa`. The usual Department abbreviations `N S`, `NS`, `S N`, `SN` and `St` are not included. |
| `punctuation` | Two spaces together, a space before a comma or after a bracket, a comma at the end, a letter next to a digit, `&` without spaces, a full stop between two words, or an unusual character. |

To correct a name, add the school to `[schools]` and run `schools build`. To record that a name with a possible error is correct, add the school to `[schools]` with its current name.

## Columns in the enrolment files

| Column | Level | Description |
| --- | --- | --- |
| `roll_number`, `academic_year`, `name` | Both | As in the school files. `name` is the name in that year. |
| `school_year` | Both | School year as text, for example `2025/26`. |
| `county` | Both | County in that year's list. Empty for post-primary schools in 2011/12: see [Limitations of the data](#limitations-of-the-data). |
| `special_school` | Primary | As in the school files. |
| `female`, `male`, `total` | Both | Enrolment on 30 September. |
| `junior_infants` to `class_6` | Primary | Enrolment by class. Available from 2020/21. |
| `special_class` | Primary | Enrolment in special classes. Available from 2020/21 to 2024/25. From 2025/26, the Department counts these pupils in their class. |
| `jc1` to `lc2` | Post-primary | Enrolment by year group. Available from 2020/21. |
| `includes_plc` | Post-primary | `true` for years whose lists include further-education colleges and Post-Leaving Certificate (PLC) enrolment. |

## Limitations of the data

- **Change in definition in 2016/17, post-primary.** Up to 2015/16, the post-primary lists include further-education colleges and PLC students. From 2016/17 they do not. Total enrolment falls by 7% between those years for this reason. Do not compare totals across this break without `includes_plc`.
- **County in the enrolment files.** The post-primary list for 2011/12 gives the local authority but not the county, so `county` is empty for that year. For other years, `county` is the Department's value for that year. The value changes between lists for nine primary and two post-primary schools: for example, Celbridge Community School (`91614B`) is in Dublin in 2017/18 and 2018/19 and in Kildare in other years. A new school can also be in a different county from the school that it replaces. A county total can therefore rise or fall in one year without a change in the number of pupils in the area.
- **Schools without a location.** The Department gives no coordinates for two special schools that opened in 2025/26: Lucan Community Special School (`20595W`) and Belmayne Community Special School (`20596B`). Their geometry and derived columns are empty.
- **Five-year change for new schools.** A school that opened in the last five years shows a large `change_5y_pct`. The figure does not describe growth of an established school.
- **Deprivation describes the area.** The index applies to the ED that contains the school building. It does not describe the pupils of the school. Use `deis` for the Department's classification of the school.
- **Generalised boundaries.** The Small Areas are generalised to 20 m. A school very near a boundary can fall in the adjacent Small Area.
- **Great-circle distance.** The access measures use the great-circle distance on a sphere with the mean radius of the Earth, 6,371.0088 km. They do not use the road network or travel time. Junior and senior primary schools often share a campus, so many primary schools have a nearest school at 0 km.
- **Temporary sites.** Some new schools operate from temporary buildings. The Department location can be the temporary site.
- **Corrected values.** The build corrects the value "Oridinary" in the primary `school_type` to "Ordinary". It gives `ethos` values one capitalisation at both levels, for example "Church of Ireland": the post-primary lists use capitals.

## Sources and licence

| Source | Publisher | Licence |
| --- | --- | --- |
| [Primary school lists](https://www.gov.ie/en/department-of-education/collections/primary-schools-enrolment-figures/), 2011/12 to 2025/26 | Department of Education | CC BY 4.0 |
| [Post-primary school lists](https://www.gov.ie/en/department-of-education/collections/post-primary-schools-enrolment-figures/), 2011/12 to 2025/26 | Department of Education | CC BY 4.0 |
| [HP Deprivation Index scores 2022](https://data.gov.ie/dataset/pobal-hp-deprivation-index-scores-2022) | Pobal | CC BY 4.0 |
| [CSO Small Areas 2022, generalised 20 m](https://data-osi.opendata.arcgis.com/datasets/9472cff586d74f2ba3c240d4344c5720_0) | Tailte Éireann | CC BY 4.0 |

`sources.toml` records the URL and SHA-256 checksum of each source file.

The files in `data/` are derived from these sources. When you use them, attribute the Department of Education, Pobal and Tailte Éireann. The code in this repository and the author's contributions to the data are dedicated to the public domain under CC0. See `LICENSE`.

## The 2022 dataset

`irish_secondary_schools_geocoded_2022.geojson` contains the 728 post-primary schools in the 2021/22 list. At that time the Department did not publish locations. The locations came from the schooldays.ie school map, joined on roll number, with 16 schools placed by hand. The Department has published locations since 2023/24, and the files in `data/` use them.

## Building the data

Prerequisites: [uv](https://docs.astral.sh/uv/).

1. Download and verify the source files into `sources/`:

   ```sh
   uv run schools fetch
   ```

2. Build the files in `data/`:

   ```sh
   uv run schools build
   ```

3. Run the tests. They check the reader and the built files:

   ```sh
   uv run pytest
   ```

To add a new school year, add a `[[source]]` entry to `sources.toml` with the file URL, the `kind` (`primary_list` or `post_primary_list`), the `academic_year` and the SHA-256 checksum. Then run the steps above. The Department changes column names from year to year. If the build fails on a new header, add it to `HEADER_MAP` in `src/irish_schools/dept.py`.

## Building the viewer

Prerequisites: [uv](https://docs.astral.sh/uv/) and Node.js 24.

1. Build the files in `data/`, as above. `schools build` also writes the Electoral Division layer to `site/public/areas/`. Commit this file with the data: the publishing workflow does not download the source files.

2. Write the viewer data, and copies of the files in `data/` for download, to `site/public/`:

   ```sh
   uv run schools web
   ```

3. Install the packages and start a development server:

   ```sh
   cd site
   npm ci
   npm run dev
   ```

4. Before you commit a change to the viewer, run `npm run lint`, `npm test` and `npm run build` in `site/`.

## Reporting an error

Open an [issue](https://github.com/urschrei/irishsecondaryschools/issues). For an error in a school's details or location, include its roll number. Errors in the Department's data are best reported to the Department at statistics@education.gov.ie.
