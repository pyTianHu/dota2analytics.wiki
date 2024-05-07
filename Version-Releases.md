# v1.0.0
## Requirements
* Data on matches and heroes => what heroes were used in the current number patch, ranked game type?
* Most picked heroes in the current number patch, ranked game type (Total count)
* Most picked heroes each side (Count per Radiant & Dire) in current number patch, ranked game type
## Technical Scope (MVP)
* Set up data ingestion from API source to Raw layer
* Set up data transformation from Raw to Bronze layer
** publicmatches fact table
** heroes dimension table
** patch dimension table 
* Set up data transformation from Bronze to Silver layer
* Set up data transformation from Silver to Gold layer
* Create metrics on Gold layer
* Create data visualization for available metrics on gold layer
## Tickets