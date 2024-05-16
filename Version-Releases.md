# v1.0.0 [In Progress]
## Requirements
* Data on matches and heroes => what heroes were used in the current number patch, normal and ranked game type?
* Most picked heroes in the current number patch, normal and ranked game type (Total count)
* Most picked heroes each side (Count per Radiant & Dire) in current number patch, normal and ranked game type
* Analysis should include only the following game modes:
  - All pick
  - Captains mode
* Analysis should include only the following lobby types:
  - lobby_type_normal
  - lobby_type_ranked_team_mm
  - lobby_type_ranked_solo_mm
  - lobby_type_ranked
* Analysis should include only the following number patches:
  - 7.35 and above
## Technical Scope (MVP)
1. Set up data ingestion from API source to Raw layer
2. Set up data transformation from Raw to Bronze layer <br>
 - publicmatches fact table<br>
 - heroes dimension table<br>
 - patch dimension table <br>
 - game_mode table <br>
 - lobby_type table <br>
- Data transformation from Raw to Bronze layer comprises of field selection.
3. Set up data transformation from Bronze to Silver layer
 - Data transformation from Bronze to Silver layer comprises of filtering rows based on criteria,
 - Preparing tables for later JOINs (identify PK's)
 - Creating composite primary keys for partitioning logic
4. Set up data transformation from Silver to Gold layer
 - Individual python pipelines to ingest data from silver layer and produce gold layer tables.
 - Gold layer do not represent the format and shape of Silver layer, this layer is completely formulated around the metrics and with the aim of pushing data to the frontend use.
5. Create metrics on Gold layer
 - Metrics data is ingested from the gold layer, and persisted in the data visualization solution
6. Create data visualization for available metrics on gold layer
 - Data visualization tool to use: TBD
## Tickets

# v2.0.0 [In Planning]
## Requirements

## Technical Scope (MVP)
* Create upstream and downstream schema tracking mechanism
## Tickets